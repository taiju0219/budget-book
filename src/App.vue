<script setup>
import { reactive, ref, computed } from 'vue'
const form = reactive({
  name: '',
  amount: null,
  type: 'expense'
})
const items = ref([
  { id: 1, name: 'お年玉', amount: 5000, type: 'income' },
  { id: 2, name: 'マンガ', amount: 500, type: 'expense' }
])
const addItem = () => {
  if (!form.name || form.amount <= 0) return
  items.value.push({
    id: Date.now(), name: form.name, amount: form.amount, type: form.type
  })
  form.name = ''
  form.amount = 0
}
const totalAmount = computed(() => {
  return items.value.reduce((sum, item) => {
    return sum + (item.type === 'income' ? item.amount : -item.amount)
    }, 0)
  })
const deleteItem = (targetId) => {
  items.value = items.value.filter(i => i.id !== targetId)
}
</script>

<template>
  <div class = "container">
    <h1>お小遣い帳</h1>
    <div class = "input-card">
      <input type="text" v-model = "form.name" placeholder = "項目名">
      <input type="number" v-model = "form.amount" placeholder = "金額">
      <div class = "input-button">
        <label>
          <input type="radio" value = "income" v-model = "form.type">          
        </label>
        <p>収入</p>
        <label>
          <input type="radio" value = "expense" v-model = "form.type">
        </label>
        <p>支出</p>
        <button @click = "addItem">登録</button>
      </div>
    </div>

    <hr>

    <div class = "balance">
      <h2>残高: {{ totalAmount }}円</h2>
    </div>

    <ul>
      <li v-for = "item in items" :key = "item.id" class = "item">
        <span>{{ item.name.toLocaleString() }}</span>
        <div class = "item-info">
        <span :class = "{ 'income-text': item.type === 'income', 'expense-text': item.type === 'expense' }">
          {{ item.amount.toLocaleString() }}円
        </span>
        <button @click = "deleteItem(item.id)">削除</button>
        </div>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.container {
  padding: 20px;
  max-width: 100%;
  margin: 0 auto;   /* 中央寄せ */
  font-family: "Helvetica Neue", Arial, sans-serif;
  color: #333;
}

h1 {
  text-align: center;
  color: #42b883;
  font-size: 24px;
}

.input-card, .balance-card {
  background: #fff;
  padding: 20px;
  border-radius: 12px; /* 角丸 */
  box-shadow: 0 4px 10px rgba(0,0,0,0.05); /* ほんのり影をつける */
  margin-bottom: 20px;
}

.input-button {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

.form-group {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 16px;
}

.radio-group {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 15px;
}

.add-btn {
  width: 100%;
  padding: 12px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  font-size: 16px;
  cursor: pointer;
  transition: opacity 0.2s;
}
.add-btn:hover { opacity: 0.9; }

.balance-card h2 {
  margin: 0;
  text-align: right;
  font-size: 28px;
}

.item-list {
  list-style: none;
  padding: 0;
}

.item {
  background: white;
  padding: 15px;
  margin-bottom: 10px;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 5px rgba(0,0,0,0.03);
}

.item-right {
  display: flex;
  align-items: center;
  gap: 10px;
}

.amount { font-weight: bold; font-size: 18px; }
.plus { color: #42b883; }
.minus { color: #ff4d4d; }

.delete-btn {
  background: #eee;
  border: none;
  color: #666;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
}
.delete-btn:hover { background: #ddd; }
.income-text { color: #007bff; font-weight: bold; }
.expense-text { color: #dc3545; font-weight: bold; }
</style>
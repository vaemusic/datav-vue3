<script setup lang="ts">
import { reactive, shallowRef } from 'vue'
import topHeader from './topHeader.vue'
import ComponentA from './components/componentA.vue'
import componentB from './components/componentB.vue'
const config2: any = reactive({
  header: ['列1', '列2', '列3'],
  data: [
    // ['张三', 30, '男'],
    // ['李四', 18, '男'],
  ],
  originalData: [
    { name: '张三', age: 30, sex: '男', address: '北京市海淀区', grade: 'A' },
    { name: '李四', age: 20, sex: '男', address: '北京市海淀区', grade: 'B' },
    { name: '王五', age: 23, sex: '男', address: '北京市海淀区', grade: 'C' },
    { name: '赵六', age: 16, sex: '男', address: '北京市海淀区', grade: 'A' },
    { name: '钱七', age: 18, sex: '男', address: '北京市海淀区', grade: 'B' },
    { name: '孙八', age: 19, sex: '男', address: '北京市海淀区', grade: 'C' },
    { name: '周九', age: 22, sex: '男', address: '北京市海淀区', grade: 'A' },
    { name: '吴十', age: 25, sex: '男', address: '北京市海淀区', grade: 'B' },
    { name: '郑十一', age: 28, sex: '男', address: '北京市海淀区', grade: 'A' },
    { name: '王十二', age: 27, sex: '男', address: '北京市海淀区', grade: 'B' },
  ],
  index: true,
  columnWidth: [50],
  align: ['center'],
})

const mouseoverHandler = (e: any) => {
  console.log(e)
}

const clickHandler = (e: any) => {
  console.log(e)
}


// 关键：初始化时筛选指定字段，赋值给config2.data
const initData = () => {
  console.log('初始化数据');

  // 遍历allData，只提取name/age/sex三个指定字段，构造成二维数组
  config2.data = config2.originalData?.map(item => [
    item.name,   // 第1列：姓名（对应header[0]）
    item.age,    // 第2列：年龄（对应header[1]）
    item.sex     // 第3列：性别（对应header[2]）
    // 若后续想新增渲染字段，直接在这里加（如item.address），并同步修改header
  ])
}

// 调用初始化函数（组件挂载时执行）
initData()

const config = reactive({
  data: [
    {
      name: '南阳',
      value: 167,
    },
    {
      name: '周口',
      value: 123,
    },
    {
      name: '漯河',
      value: 98,
    },
    {
      name: '郑州',
      value: 75,
    },
    {
      name: '西峡',
      value: 66,
    },
  ],
  colors: ['#e062ae', '#fb7293', '#e690d1', '#32c5e9', '#96bfff'],
  unit: '万元',
  textColor: 'red',
})

const currentComponent = shallowRef(ComponentA)

function changeComponent() {
  currentComponent.value = currentComponent.value === ComponentA ? componentB : ComponentA
}
</script>

<template>

  <!-- <topHeader />
  <div flex>
    <div h100 w80>
      <dv-button w20 @click="changeComponent">
        切换
      </dv-button>
      <KeepAlive>
        <component :is="currentComponent" />
      </KeepAlive>
    </div>
    <div h100 w80>
      <dv-border-box4 :color="['blue', 'yellow']">
        11
      </dv-border-box4>
    </div>
    <div h100 w80>
      <dv-border-box4>11</dv-border-box4>
    </div>
  </div>
  <div flex>
    <div h100 w80>
      <dv-border-box12 :color="['green', 'red']">
        11
      </dv-border-box12>
    </div>
    <div h100 w80>
      <dv-border-box12 :color="['red', 'yellow']">
        11
      </dv-border-box12>
    </div>
    <div h100 w80>
      <dv-border-box11 title="测试标题">
        11
      </dv-border-box11>
    </div>
    <div>
      <dv-capsule-chart :config="config" style="width:25rem;height:15rem" />
    </div>
  </div> -->
  <dv-scroll-board :config="config2" style="width:500px;height:220px" @mouseover="mouseoverHandler"
    @click="clickHandler" />
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>

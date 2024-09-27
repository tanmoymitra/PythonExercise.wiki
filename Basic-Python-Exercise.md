# Exercise 1: Calculate the multiplication and sum of two numbers
Given two integer numbers, write a Python code to return their product only if the product is equal to or lower than 1000. Otherwise, return their sum.

`num1 = int(input("Number 1# "))
`num2 = int(input("Number 2# "))`

`def calculateProduct(n1, n2):`
  `product = n1*n2`
  `if product <= 1000:`
    `return product`
  `else:`
    `return n1+n2`

`result = str(calculateProduct(num1, num2))`
`print("The result is "+result)`
# neuralnetwork-notebookml
> Project developed as part of the DIO challenge **"Creating a Thematic Notebook with NotebookLM"**.

## 📖 Overview

Artificial Neural Networks (ANNs) are one of the fundamental technologies behind modern Artificial Intelligence. They are widely used in image recognition, natural language processing, recommendation systems, and many other applications.

This project documents my study process using **NotebookLM** as an AI-assisted learning tool. The repository contains the sources used, prompt engineering experiments, lessons learned, and a concise study guide for future reference.

---

# 🎯 Objectives

The main goals of this study were:

* Understand the biological inspiration behind neural networks.
* Learn how artificial neurons work.
* Understand forward propagation and backpropagation.
* Differentiate activation functions.
* Understand gradient descent and optimization.
* Explore the architecture of Deep Neural Networks.
* Practice prompt engineering using NotebookLM.
* Build a reusable study guide.

---

# 📚 Source Curation

The following open-access references were uploaded to NotebookLM:

## 1. Neural Networks and Deep Learning

**Author:** Michael Nielsen

[https://neuralnetworksanddeeplearning.com/](https://neuralnetworksanddeeplearning.com/)

---

## 2. Deep Learning Book

Ian Goodfellow, Yoshua Bengio, Aaron Courville

[https://www.deeplearningbook.org/](https://www.deeplearningbook.org/)

---

## 3. Stanford CS231n Notes

Convolutional Neural Networks for Visual Recognition

[https://cs231n.github.io/](https://cs231n.github.io/)

---

## 4. TensorFlow Documentation

[https://www.tensorflow.org/guide](https://www.tensorflow.org/guide)

---

## 5. PyTorch Tutorials

[https://pytorch.org/tutorials/](https://pytorch.org/tutorials/)

---

# 🤖 Prompt Engineering

## Prompt 1

> Explain Neural Networks as if I were a beginner with programming experience but no AI background.

### Result

* Excellent conceptual explanation.
* Easy-to-understand analogies.
* Needed additional prompts for mathematical details.

---

## Prompt 2

> Explain the mathematical foundation of backpropagation using calculus and matrix notation.

### Result

* Good mathematical explanation.
* Required follow-up prompts to clarify the chain rule.

---

## Prompt 3

> Compare Perceptron, Multilayer Perceptron and Deep Neural Networks.

### Result

Generated a useful comparison table.

---

## Prompt 4

> Explain the differences between Sigmoid, Tanh, ReLU and Softmax activation functions.

### Result

Very detailed explanation including:

* advantages
* disadvantages
* common use cases

---

## Prompt 5

> Create a learning roadmap for mastering Neural Networks in 30 days.

### Result

Provided a structured study plan divided into weekly milestones.

---

# 🩹 Challenges ("Scars")

During the interaction with NotebookLM, some difficulties emerged:

* Very broad prompts generated generic answers.
* Mathematical explanations often required follow-up prompts.
* Complex topics became much clearer after asking for practical examples.
* Asking for comparisons usually produced better learning material than asking for isolated definitions.

Example improvement:

❌ "Explain Backpropagation."

✅ "Explain Backpropagation step-by-step using a simple neural network with one hidden layer and include a numerical example."

---

# 📘 Mini Study Guide

## What is a Neural Network?

A Neural Network is a computational model inspired by biological neurons. It consists of interconnected layers of artificial neurons capable of learning patterns from data.

---

## Main Components

* Input Layer
* Hidden Layers
* Output Layer
* Weights
* Bias
* Activation Function

---

## Learning Process

1. Receive input
2. Perform Forward Propagation
3. Calculate loss
4. Perform Backpropagation
5. Update weights using Gradient Descent
6. Repeat until convergence

---

## Activation Functions

### Sigmoid

* Output between 0 and 1
* Good for binary classification
* Suffers from vanishing gradients

### Tanh

* Output between -1 and 1
* Better centered than Sigmoid

### ReLU

* Most common hidden-layer activation
* Computationally efficient

### Softmax

* Converts outputs into probabilities
* Used in multiclass classification

---

## Loss Functions

* Mean Squared Error (Regression)
* Binary Cross Entropy
* Categorical Cross Entropy

---

## Optimizers

* Gradient Descent
* Stochastic Gradient Descent (SGD)
* Adam
* RMSProp

---

# 📖 Glossary

| Term            | Definition                                  |
| --------------- | ------------------------------------------- |
| Neuron          | Basic computational unit                    |
| Weight          | Importance assigned to an input             |
| Bias            | Adjustable constant added before activation |
| Epoch           | One complete pass through the dataset       |
| Batch           | Portion of the dataset used during training |
| Learning Rate   | Step size used to update weights            |
| Overfitting     | Model memorizes training data               |
| Underfitting    | Model fails to learn patterns               |
| Gradient        | Direction of greatest increase of the loss  |
| Backpropagation | Algorithm that computes gradients           |

---

# 🔄 Reusable Prompts

### Beginner Explanation

> Explain this topic assuming I know programming but not machine learning.

---

### Deep Explanation

> Explain the mathematics behind this concept with formulas and practical intuition.

---

### Comparison

> Compare these concepts in a table including advantages, disadvantages and use cases.

---

### Practical Example

> Solve a complete numerical example step-by-step.

---

### Interview Preparation

> Generate ten interview questions about Neural Networks with detailed answers.

---

# 💡 Key Takeaways

* Neural Networks are built from interconnected artificial neurons.
* Learning happens by adjusting weights through backpropagation.
* Activation functions introduce non-linearity.
* Optimizers improve convergence during training.
* Effective prompt engineering significantly improves AI-generated study material.

---

# 🚀 Technologies Used

* NotebookLM
* GitHub
* Markdown
* Artificial Intelligence
* Prompt Engineering

---

# 👨‍💻 Author

Developed as part of the DIO AI Learning Challenge to demonstrate the use of NotebookLM for active learning and technical knowledge organization.

## Abstract
An Artificial Neural Network is one of many computation model forms that lie on machine learning.
It derives its roots from the structure of biological neural networks that constitute animal brains.

Neural networks are used to perform specific cognitive tasks. They are usually visualized as connections of neurons in layers which are implemented in linear systems.

Let there be a network structure with three layers:
 - an input layer (green)
 - a hidden layer (blue)
 - an output layer (yellow)

Each layer has also unique amount of neurons in it. 
In this case, there are two input neurons, five neurons in hidden layer and an output neuron.  
![neural_net]

Some models of neural networks might also have a specific type of neuron called "bias neuron",
which helps on shifting the activation of neuron from side to side.

## Introduction
Neural networks can be thought as a function. The network takes an input as a vector,
the layers modify it depending on the trained weight and bias matrices and finally it spits out an output as an activation of output neurons as a vector.

To understand how this function "functions", it is necessary to lay down the foundational mathematics of it.
First, there is a neuron. Neuron can be thought as a single element *n* in layers.</br>
** 3-dimensional vector constructed from input neurons. ** 
![neuron_vector_1]



[neural_net]: https://upload.wikimedia.org/wikipedia/commons/3/3c/Neuralnetwork.png
[weighted_sum]: http://chart.googleapis.com/chart?cht=tx&chl=\sum_i^n%20w_i\cdot%20x_i
[neuron_vector_1]: http://chart.googleapis.com/chart?cht=tx&chl=\begin{bmatrix}n_1\\n_2\\n_3\end{bmatrix}


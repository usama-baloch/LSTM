## About the Flow of this Pipeline:

### 1. Imports:
* Libraries: numpy, pandas, matplotlib, sklearn, and PyTorch (torch, nn, optim).
* Key tools:
  MinMaxScaler → normalize stock prices between -1 and 1.
  mean_squared_error → evaluation metric.

### 2. Loading Data:
* A function stocks_data() loads CSV files for stock prices (Google, IBM, Apple).
* Focus is on IBM stock.
* Plots IBM’s closing price over time to visualize trends.

### 3. Preprocessing:
* Missing values handled with forward-fill (ffill).
* Stock prices scaled using MinMaxScaler → crucial for training neural nets efficiently.

### 4. Creating Sequences:
* The dataset is split into train/test sets.
* Data is reshaped into sequences:
    * Example: if sequence length = 20, the model sees 20 past days to predict the 21st day.
* This transforms time series into supervised learning format:
   X = [day1, day2, ..., day20]
   y = [day21]


### 5. LSTM Model Definition:
* The model is defined as a class inheriting nn.Module.
* Layers:
    * LSTM layer → captures sequential dependencies.
    * Linear layer → maps hidden state to stock price prediction.

### 6. Training:
* Uses MSE loss (mean squared error).
* Optimizer: Adam.
* Model trained for multiple epochs on training data.
* During training:
    * Input sequences fed into LSTM.
    * Hidden state carried across time steps.
    * Predictions compared with actual values → loss backpropagated.

### 7. Evaluation:
* Predictions are made on test data.
* Results are inverse-transformed using MinMaxScaler.inverse_transform() to get back to actual stock prices.
* Predicted vs. actual stock prices plotted for visual comparison.


## DATASET:
You can download the dataset from this link: [dataset link](https://www.kaggle.com/datasets/borismarjanovic/price-volume-data-for-all-us-stocks-etfs)

  

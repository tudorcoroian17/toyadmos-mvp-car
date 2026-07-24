| Model file name | Extension | Description | Trained on |
| - | - | - | - |
| `c1_ae_bl.keras` | `.keras` | Baseline autoencoder model | Case 1 |
| `c1_ae_q_int8.tflite` | `.tflite` | Quantised autoencoder with all weights and activations on `int8` and all biases on `int32` | Case 1 |
| `c1_ae_p_50.keras` | `.keras` | Pruned autoencoder model, not quantised, with sparsity target of 0.5 | Case 1 |
| `c1_ae_w_16.keras` | `.keras` | Clustered (weight sharing) autoencoder, with K=16 (K-Means Clustering) | Case 1 | 

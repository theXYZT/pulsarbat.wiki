## v0.1 - Minimum Viable Product

The 0.1.0 release will be a minimum viable product for processing pulsar data. This will include the most basic functions that will form a complete pipeline (for example, making a pulse profile from raw baseband data).

* **Signals**: Objects that contain signals and associated metadata.

* **Readers**: General-purpose objects that read data into Signal objects.
  * Baseband Readers: Wrappers around the `StreamReader` object from the `baseband` package.

* **Signal functions**: Transforms/Reductions that modify/process Signal objects
  * Dedispersion: Coherent and incoherent dedispersion.
  * Concatenation: Concatenating multiple signals along time or frequency.
  * STFT: Simple "rectangular window, no overlap" filterbank.
  * Convolution/Deconvolution

* **Phase Prediction**: Pulsar phase prediction using Polycos.

* **Pulse Folding**: Folding radio pulsar data into pulse profiles.
  * Pulse Profiles: Folding over a given sub-integration.
  * Pulse Stacks: Folding individual pulses.

* **DASK Compatibility**: Every feature above should be "parallelizable" with `dask`.
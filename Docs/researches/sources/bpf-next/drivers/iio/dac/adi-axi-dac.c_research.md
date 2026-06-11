# Research: sources/bpf-next/drivers/iio/dac/adi-axi-dac.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/adi-axi-dac.c`
- Purpose: IIO backend driver for Analog Devices AXI DAC FPGA IP, with a generic mode and an `axi-ad3552r` mode that also acts as a transport/control shim for an attached AD3552R high-speed DAC child device.
- Important symbols/config: large AXI register map (`AXI_DAC_*`), `struct axi_dac_state`, DDS tone sysfs extensions (`frequency{0,1}`, `scale{0,1}`, `phase{0,1}`), backend ops tables `axi_dac_generic_ops` and `axi_ad3552r_ops`, DT matches `adi,axi-dac-9.1.b` and `adi,axi-ad3552r`.
- Dependencies/integration/risk: depends on `regmap`, `iio_backend`, DMA-engine IIO buffers, clocks, firmware child nodes, and `ad3552r-hs` platform data hooks; probe enforces major-version compatibility and forces `R1_MODE` for per-channel DMA behavior. Watch the sample-rate retune loop in `axi_dac_set_sample_rate()`: it passes `tone` as `freq` and `freq` as `tone_2` to `__axi_dac_frequency_set()`, which looks like an argument-order bug and could corrupt DDS retuning.

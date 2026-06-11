# Research: sources/bpf-next/drivers/iio/adc/adi-axi-adc.c

Source group: `group-001929-ad60d43b428c`
Grouped report: `Docs/researches/groups/group-001929-ad60d43b428c_research.md`

## `sources/bpf-next/drivers/iio/adc/adi-axi-adc.c`
- Purpose: platform driver for ADI AXI ADC FPGA IP blocks, exported through the IIO backend framework so frontend ADC drivers can delegate enable/disable, buffer, calibration, lane-delay, and format control into the FPGA capture block.
- Important symbols: `struct adi_axi_adc_state` wraps a regmap-backed MMIO block and mutex; `adi_axi_adc_ops`, `adi_ad485x_ops`, and `adi_ad408x_ops` define backend capability subsets; `struct axi_adc_info` binds compatible strings to backend behavior and optional child-platform data.
- Configuration: probe ioremaps BAR0, reads the IP version from `ADI_AXI_REG_VERSION`, enforces major-version compatibility, enables the device clock, and registers a backend instance selected by OF match (`adi,axi-adc-10.0.a`, `adi,axi-ad408x`, `adi,axi-ad485x`, `adi,axi-ad7606x`).
- Integration role: backend ops let frontend drivers control sample edge, sign/offset-binary formatting, test-pattern checking, per-lane delay taps, oversampling, data size, and DMA-based buffer allocation; the AD7606 variant also exposes raw register bridge helpers and can spawn a child platform device from DT child node `reg = 0`.
- Dependencies: regmap MMIO, common ADI AXI version helpers, clocks, IIO backend core, IIO DMAengine buffers, and platform child-device registration.
- Risks/study notes: the low-level `axi_adc_raw_write()`/`axi_adc_raw_read()` helpers do not propagate regmap call failures, so the AD7606 register bridge path has weak error reporting; child-node creation is deliberately strict and errors out if `has_child_nodes` is false or the child `reg` is not zero.

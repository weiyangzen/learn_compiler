# Research: sources/bpf-next/drivers/media/pci/pt3/pt3.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pt3/pt3.c`
- Purpose: PT3 core driver handling PCI probe/remove, frontend attachment, tuner/LNB/LNA shared-power control, FE initialization sequencing, DMA fetch-thread lifecycle, and PM suspend/resume.
- Important symbols/config: module params `one_adapter` and `num_bufs`; `adap_conf[]` for the 4 FE slots; helper `pt3_demod_write()`; shared power controls `pt3_lnb_ctrl()`, `pt3_set_tuner_power()`, `pt3_set_lna()`, `pt3_set_voltage()`; board init `pt3_fe_init()`; streaming lifecycle `pt3_start_streaming()`/`pt3_stop_streaming()`.
- Dependencies/integration: depends on `pt3.h`, external TC90522/QM1D1C0042/MxL301RF modules, and helper subsystems in `pt3_dma.c` and `pt3_i2c.c`. Probe uses managed PCI mapping, registers one I2C adapter, creates FE adapters, then runs hidden ROM-based demod/tuner init.
- Risks/study notes: power resources are shared across FE pairs, so refcount bugs would affect unrelated tuners; initial tuning is mandatory per comments to avoid in-module tuner interference; `one_adapter` changes DVB adapter ownership model and makes FE lookup indirect.

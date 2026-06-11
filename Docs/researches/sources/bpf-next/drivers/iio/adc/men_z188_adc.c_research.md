# Research: sources/bpf-next/drivers/iio/adc/men_z188_adc.c

Source group: `group-001932-b7232659a93f`
Grouped report: `Docs/researches/groups/group-001932-b7232659a93f_research.md`

## `sources/bpf-next/drivers/iio/adc/men_z188_adc.c`
- Purpose: simple MCB-bus IIO ADC driver for the MEN 16z188 core, exposing eight voltage channels as raw reads from MMIO registers.
- Important symbols/config: `men_z188_config_channels()` sets auto mode and forces voltage mode on all channels; `ADC_DATA()` and `ADC_OVR()` decode the 16-bit channel register; `struct z188_adc` only stores mapped resource/base.
- Dependencies: MCB subsystem, MMIO, basic non-devm IIO registration.
- Integration role: `probe()` allocates IIO state, requests and maps MCB memory, configures channels, registers the IIO device, and stores the device pointer; `remove()` unregisters, unmaps, and releases memory.
- Risks: minimal error handling and no scale info; manual `ioremap`/`iounmap` and `iio_device_register`/`unregister` lifecycle instead of devm; channel configuration loop uses `readl(addr + i)`/`writel(addr + i)` which is byte-stepped and notable to review carefully.
- Study notes: this is a legacy-style bus driver, useful mainly for MMIO/IIO skeleton understanding rather than advanced ADC behavior.

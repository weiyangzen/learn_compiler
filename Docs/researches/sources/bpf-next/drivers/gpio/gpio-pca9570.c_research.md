# Research: sources/bpf-next/drivers/gpio/gpio-pca9570.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-pca9570.c`
A compact output-only I2C GPO expander driver for PCA9570/PCA9571 and the SLG7XL45106 variant, the latter using a fixed register command (`SLG7XL45106_GPO_REG`). `struct pca9570_chip_data` provides `ngpio` and optional command byte, while `struct pca9570` caches the current output byte under a mutex and routes reads/writes through SMBus byte or byte-data ops depending on the device. Integration is plain i2c/of gpiochip registration with `can_sleep = true`; the main visible risk is that probe reads the initial output latch into `gpio->out` but ignores any read error, so later `set()` operations may be based on stale or uninitialized cache state.

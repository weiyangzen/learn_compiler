# Research: sources/bpf-next/drivers/gpio/gpio-octeon.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-octeon.c`
A minimal Cavium Octeon MMIO GPIO driver: 20 lines, no IRQ support, and direct CSR access via `cvmx_{read,write}_csr()`. The main hardware quirk is `bit_cfg_reg()`, which accounts for the configuration-register discontinuity after GPIO 15; `octeon_gpio_dir_out()` sets the level first and then enables `tx_oe` in `cvmx_gpio_bit_cfgx`. Integration is a straightforward platform+OF gpiochip (`cavium,octeon-3860-gpio`), and the main study note is how little abstraction exists here: no locking, fixed `base = 0`, and `register_base` stored as a raw `u64` cast from the MMIO mapping.

# Research: sources/bpf-next/drivers/staging/sm750fb/ddk750_chip.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/ddk750_chip.c`
- Purpose: chip-identification and clock/VRAM initialization code for the SM718/SM750/SM750LE family, including PLL calculation/formatting and global HW bring-up.
- Important symbols: global `chip`, `sm750_get_chip_type()`, `sm750_set_chip_type()`, clock helpers (`get_mxclk_freq`, `set_chip_clock`, `set_memory_clock`, `set_master_clock`), `ddk750_get_vm_size()`, `ddk750_init_hw()`, `sm750_calc_pll_value()`, `sm750_format_pll_reg()`.
- Dependencies/integration: uses MMIO register helpers from `ddk750_chip.h` plus gate/power helpers from `ddk750_power.h`. `ddk750_mode.c` reuses the PLL routines.
- Integration role: provides the hardware-specific clocking and memory sizing primitives other SM750 display code builds on.
- Risks: chip type is a global singleton, so multi-device assumptions are weak. Clock programming clamps frequencies and approximates requested PLL values; exact output is not guaranteed. Some behavior differs sharply for SM750LE, including fixed clocks and optional legacy I/O programming.
- Study notes: `ddk750_init_hw()` is the main initialization narrative; `sm750_calc_pll_value()` is the core numeric routine worth validating if timing bugs appear.

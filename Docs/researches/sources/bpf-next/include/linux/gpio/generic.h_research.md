# Research: sources/bpf-next/include/linux/gpio/generic.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/generic.h`
- Purpose: generic MMIO GPIO helper layer for simple register-mapped controllers.
- Important symbols/config: flag bits like `GPIO_GENERIC_BIG_ENDIAN`, `GPIO_GENERIC_UNREADABLE_REG_SET/DIR`, `GPIO_GENERIC_READ_OUTPUT_REG_SET`, `GPIO_GENERIC_NO_OUTPUT/NO_INPUT`, `GPIO_GENERIC_PINCTRL_BACKEND`; config struct `gpio_generic_chip_config`; runtime struct `gpio_generic_chip` embeds `gpio_chip`, register pointers, read/write callbacks, shadow registers `sdata/sdir`, and `raw_spinlock_t`.
- Dependencies/integration: builds directly on `gpio/driver.h`; drivers initialize with `gpio_generic_chip_init()` and may use wrappers `gpio_generic_chip_set()`, `gpio_generic_read_reg()`, `gpio_generic_write_reg()`.
- Risks: unreadable direction/set registers force shadow-state correctness; endianness and bit-order flags are easy to misconfigure; wrappers warn if ops/callbacks were never populated.
- Study notes: lock guard macros (`DEFINE_LOCK_GUARD_1`) provide scoped locking wrappers around the raw spinlock, which is notable for IRQ-safe register shadow updates.

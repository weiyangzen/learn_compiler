# Research: sources/bpf-next/include/linux/mfd/da9150/core.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/da9150/core.h`
Purpose: core shared definitions for the DA9150 MFD driver, especially device state, platform data, IRQ numbering, and low-level register/QIF access prototypes. Important symbols: `struct da9150`, `struct da9150_pdata`, fuel-gauge tuning via `struct da9150_fg_pdata`, paging constants (`DA9150_REG_PAGE_SHIFT/MASK`), 21 logical IRQ IDs, and helpers like `da9150_reg_read()`, `da9150_set_bits()`, and QIF bulk accessors. Dependencies/integration: depends on `device`, `i2c`, `interrupt`, and `regmap`; child blocks such as charger or fuel-gauge drivers consume the shared `struct da9150` and IRQ base. Risks/study notes: function prototypes expose raw `u16` register addressing and `u8` values, so page semantics and endianness stay the caller’s responsibility; `irq_base` in both pdata and runtime state implies legacy IRQ-domain integration that needs consistent setup.

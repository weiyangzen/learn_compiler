# Research: sources/bpf-next/drivers/net/phy/national.c

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/national.c`
- Purpose: Minimal driver for National Semiconductor `DP83865`, mainly interrupt support and vendor-specific initialization.
- Important symbols/config:
  - Interrupt registers: `DP83865_INT_STATUS`, `DP83865_INT_MASK`, `DP83865_INT_CLEAR`.
  - Vendor extended-memory access uses `NS_EXP_MEM_ADD`/`NS_EXP_MEM_DATA`.
  - `ALL_FALLBACK_ON` enables proprietary gigabit fallback behavior.
- Dependencies:
  - Uses plain phylib register access and `module_phy_driver`; no private state or custom status parsing.
- Integration role:
  - `ns_config_init()` enables gigabit fallback, disables 10BASE-T HDX loopback through extended memory, then ACKs interrupts.
  - `ns_config_intr()` and `ns_handle_interrupt()` provide standard IRQ mask/ack/trigger-machine plumbing.
- Risks:
  - `ns_exp_read()` returns `u8` but reads from `phy_read()`, so upper bits are discarded by design; callers here only touch small vendor fields.
  - Most vendor accesses ignore return values, reflecting an older/simple style.
- Study notes:
  - This file is a good example of a small “glue” PHY driver where the generic state machine does almost all link work.

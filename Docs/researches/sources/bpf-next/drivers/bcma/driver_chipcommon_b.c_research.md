# Research: sources/bpf-next/drivers/bcma/driver_chipcommon_b.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_chipcommon_b.c`
- Purpose: support for the “ChipCommon B” unit, mainly MII management register access.
- Important symbols/config: `bcma_chipco_b_mii_write()`, `bcma_core_chipcommon_b_init()`, `bcma_core_chipcommon_b_free()`, local `bcma_wait_reg()`.
- Dependencies: `ioremap/iounmap`, raw MMIO readl/writel, BCMA address constants.
- Integration role: optional side-unit initialization that maps a second address space and provides an MII write path.
- Risks/study notes: `bcma_core_chipcommon_b_init()` sets `setup_done` before `ioremap()` succeeds, so an `-ENOMEM` failure leaves the instance marked initialized with `mii == NULL`, which is a visible reinit hazard.

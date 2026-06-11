# Research: sources/bpf-next/drivers/scsi/mvsas/mv_chips.h

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_chips.h`
- Purpose: shared low-level MMIO/PIO helpers and chip-family-independent inline routines for the Marvell SAS drivers.
- Important symbols: register access macros (`mr32`, `mw32`, `mw32_f`), command-port helpers `mvs_cr32()/mvs_cw32()`, split-port accessors for PHY/CFG/VSR/IRQ registers, common PHY tuning `mvs_phy_hacks()`, interrupt worker `mvs_int_full()`, and generic ring/PRD helpers.
- Dependencies: assumes the includer provides `struct mvs_info`, register enums, and dispatch macros like `MVS_CHIP_DISP`.
- Integration role: this is the shared substrate used by both `mv_64xx.c` and `mv_94xx.c`.
- Risks: the `iow16`/`iow8` macros are visibly malformed compared with `iow32` and appear to pass the wrong arguments to `outw/outb`; they are likely unused, but the definitions are suspicious. `mvs_write_port_cfg_addr()` and `mvs_write_port_vsr_addr()` add fixed `mdelay(10)` delays on every address write, which is simple but expensive.
- Study notes: `mvs_int_full()` is the core interrupt demux path: RX completion, per-port events, family-specific NCQ error handling, SATA-reg-set cleanup, then central interrupt ack.

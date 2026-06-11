# Research: sources/bpf-next/include/linux/mfd/idt82p33_reg.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/idt82p33_reg.h`
Purpose: register/bit definitions for Renesas/IDT 82P33xxx SyncE/DPLL hardware. Important symbols: `REG_ADDR(page, offset)`, DPLL1/2 register addresses for TOD, operating mode/status, holdover frequency, sync edge, soft reset, trigger helpers like `TOD_TRIGGER()`, mode/status masks, and enums for PLL modes, hardware TOD triggers, and DPLL states. Dependencies/integration: standalone macro header for timing/synchronization drivers working with two DPLLs and TOD trigger machinery. Risks/study notes: masks are mostly unshifted raw field widths, unlike some other headers; callers must inspect accompanying `_SHIFT` constants. Only a subset of the chip’s space is modeled here, so derived behavior beyond these blocks should not be assumed.

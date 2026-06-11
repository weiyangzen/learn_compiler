# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_base.h

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_base.h`
Purpose: master internal header defining Matrox device state, register macros, helper prototypes, capability flags, and synchronization/debug scaffolding. Important symbols: `struct matrox_fb_info`, `struct matrox_hw_state`, `struct matrox_switch`, `struct matroxfb_driver`, MMIO register constants/macros, PLL/cache structs, and output routing enums. Dependencies/integration: included by essentially every Matrox source file; it is the shared contract for MMIO access, state layout, exported helpers, and per-chip backends. Risks/study notes: large surface area means structural changes ripple widely; field semantics are tightly coupled to handwritten MMIO sequences, and some macros depend on a local variable named `minfo`, which is easy to misuse.

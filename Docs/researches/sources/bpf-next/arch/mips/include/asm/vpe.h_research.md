# Research: sources/bpf-next/arch/mips/include/asm/vpe.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/vpe.h`
- Public interface and state definitions for the MIPS VPE loader/runtime, including virtual processing elements, thread contexts, notifications, and program memory sizing.
- Important symbols: `struct vpe`, `struct tc`, `struct vpe_notifications`, `struct vpe_control`, `P_SIZE`, `MAX_VPES`, state enums, and APIs such as `alloc_vpe`, `vpe_run`, `vpe_notify`, `vpe_alloc/start/stop/free`.
- Risks/study notes: this is concurrency-heavy control-plane state guarded by spinlocks and lists; loader memory sizing differs by config and may affect ELF loading behavior.

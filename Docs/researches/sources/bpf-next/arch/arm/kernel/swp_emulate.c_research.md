# Research: sources/bpf-next/arch/arm/kernel/swp_emulate.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/swp_emulate.c`
Emulates deprecated user-mode `SWP/SWPB` via `ldrex/strex` sequences when ARMv7+ CPUs disable or lack native support. Key pieces are `__user_swpX_asm`, `emulate_swpX()`, `swp_handler()`, `swp_hook`, and the `/proc/cpu/swp_emulation` stats path under `CONFIG_PROC_FS`; it depends on undef-hook dispatch from `traps.c`, user-access helpers, perf software events, and ARM condition decoding. Integration role is compatibility for old binaries; risks include best-effort counters (`swpcounter` etc. are plain globals), retry loops on `-EAGAIN`, alignment rejection for word SWP only, and fault signaling being synthesized via `arm_notify_die()` rather than propagating syscall-like errors.

# Research: sources/bpf-next/arch/powerpc/kernel/syscalls/syscall.tbl

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/syscalls/syscall.tbl`
- Purpose: declarative syscall number/ABI mapping table for PowerPC.
- Important symbols/config: columns are `<number> <abi> <name> <entry point> <compat entry point>`. ABI tags include `common`, `nospu`, `spu`, `32`, `64`.
- Dependencies: consumed by `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`, then compiled via generated headers into `systbl.c` and exported unistd headers.
- Integration role: single source of truth for native/compat/SPU syscall numbering and handler selection, including PPC-specific entries like `sys_ppc_*`, `swapcontext`, `switch_endian`, and `sys_debug_setcontext`.
- Risks: renumbering or tag mistakes are ABI breaks. Some entries intentionally differ by ABI or are `sys_ni_syscall`; these distinctions matter for compat and legacy interfaces.
- Study notes: useful for tracing where a userspace number ends up. This table also shows which PPC oddities are architecture-private rather than generic Linux syscalls.

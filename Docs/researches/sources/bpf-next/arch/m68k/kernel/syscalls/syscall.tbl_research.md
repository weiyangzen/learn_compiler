# Research: sources/bpf-next/arch/m68k/kernel/syscalls/syscall.tbl

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/syscalls/syscall.tbl`
- Declarative syscall number map for m68k, including legacy compat entries, arch-specific syscalls, and modern time64 additions.
- Important content: `cacheflush`=`123`, `get/set_thread_area`=`333/334`, `atomic_cmpxchg_32`=`335`, `atomic_barrier`=`336`, `clone3`=`435`; many legacy `*_time32` and `*_16` entry points remain present.
- Integration/risk/study notes: this table is the syscall ABI source of truth for generated headers and `sys_call_table`. Number changes are ABI breaks.

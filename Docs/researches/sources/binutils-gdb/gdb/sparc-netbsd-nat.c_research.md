# Research: sources/binutils-gdb/gdb/sparc-netbsd-nat.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-netbsd-nat.c`
NetBSD/sparc native glue plus kernel-VM support. It sets `sparc_gregmap`/`sparc_fpregmap` to NetBSD layouts, registers an `inf_ptrace_target` via `sparc_target`, and provides `sparc32nbsd_supply_pcb` to reconstruct register state from a kernel `pcb` for `bsd-kvm`. Risk/study note: PCB reconstruction assumes a specific `cpu_switch` save pattern and uses `sparc_supply_rwindow`, so stack/register-window conventions are part of the ABI contract.

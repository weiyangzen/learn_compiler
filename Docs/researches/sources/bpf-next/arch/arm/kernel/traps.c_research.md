# Research: sources/bpf-next/arch/arm/kernel/traps.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/traps.c`
Central ARM exception/trap handling: backtraces, undefined-instruction dispatch, ARM-private syscall handling, oops serialization, vector-page setup, and bad-stack handling. Important symbols include `dump_*` helpers, `die()/arm_notify_die()`, undef-hook registration plus `call_undef_hook()`, `do_undefinstr()`, `arm_syscall()`, `early_trap_init()`, TLS emulation hook setup, FIQ-as-NMI, and `arch_sync_kernel_mappings()` under `CONFIG_VMAP_STACK`; dependencies span unwind/backtrace code, kprobes/NMI/kexec, cache flushing, kuser helpers, Spectre BHB vector patching, and user-access helpers. Integration role is foundational arch exception plumbing; risks include many config-dependent paths, careful PC adjustment semantics, linear undef-hook last-match behavior in `call_undef_hook()`, and extremely sensitive interaction with vector code layout and vmalloc stack faults.

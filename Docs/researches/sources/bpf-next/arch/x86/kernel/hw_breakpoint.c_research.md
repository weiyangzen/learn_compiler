# Research: sources/bpf-next/arch/x86/kernel/hw_breakpoint.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/hw_breakpoint.c`
- Purpose: x86 hardware breakpoint backend for perf/ptrace/KVM using CPU debug registers DR0-DR7.
- Important symbols/state: per-CPU `cpu_dr7`, `cpu_debugreg[]`, `bp_per_reg[]`; encoders `__encode_dr7()` / `encode_dr7()` / `decode_dr7()`; install/uninstall paths `arch_install_hw_breakpoint()` / `arch_uninstall_hw_breakpoint()`.
- Parsing/validation: `arch_build_bp_info()` and `hw_breakpoint_arch_parse()` translate generic perf attrs into x86 debug-register encodings, enforce length/alignment, reject CPU-entry-area overlaps, and gate AMD range breakpoints on `X86_FEATURE_BPEXT`.
- Safety constraints: `within_cpu_entry()` blocks breakpoints over CPU entry area, GDT/TSS, TLB state, and per-CPU debug state to avoid recursive or catastrophic debug traps during entry code.
- Exception handling: `hw_breakpoint_handler()` inspects DR6 trap bits, calls `perf_bp_event()` for matching per-CPU breakpoints, sets RF for execute breakpoints, and leaves combined/user cases to `do_debug()`. Exported `hw_breakpoint_restore()` restores CPU debug registers, including KVM use.
- Risks/study notes: ordering barriers around DR7 vs `cpu_dr7` are there for NMI consistency; execute breakpoints are treated differently from data breakpoints because they fault rather than trap.

# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-noadv.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-noadv.c`
Purpose: ptrace/hwdebug backend for CPUs without advanced debug regs, using MSR stepping bits and generic hw-breakpoint/DABR-style facilities.

Important symbols/configuration: single-step helpers toggle `MSR_SE`/`MSR_BE`; `ppc_gethwdinfo()` reports watchpoint-only capabilities and DAWR/ARCH_31 feature bits; `ptrace_set_debugreg()` emulates one DABR over `arch_hw_breakpoint` and optional perf breakpoints; `ppc_set_hwdebug()` allocates watchpoints via `nr_wp_slots()`.

Dependencies/integration: alternative provider to `ptrace-adv.c`; depends on generic hw-breakpoint infrastructure when `CONFIG_HAVE_HW_BREAKPOINT` is on, otherwise falls back to thread-local breakpoint metadata.

Risks: ABI exposes only a simplified interface even when hardware supports multiple slots; dual implementations under `CONFIG_HAVE_HW_BREAKPOINT` vs not can diverge; address/type validation is conservative but nontrivial.

Study notes: compare with `ptrace-adv.c` to see how the same ptrace API is mapped onto very different hardware models.

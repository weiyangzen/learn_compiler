# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_syscall.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_syscall.c`
- Purpose: x86_64-focused regression suite for uprobe/uretprobe syscall-backed implementation details, including register fidelity, optimized uprobes/USDTs, shadow stack compatibility, attach/detach races, and explicit error syscalls.
- Important symbols: assembly helpers `uprobe_regs_trigger()`, `uprobe_regs()`, `uretprobe_syscall_call*()`, optimized-probe helpers `find_uprobes_trampoline()`, `find_nop5()`, attach-check helpers `check_attach()`/`check_detach()`, race workers `worker_trigger()`/`worker_attach()`, and subtests like `test_uprobe_multi()`, `test_uprobe_session()`, `test_uprobe_usdt()`.
- Dependencies: `uprobe_syscall.skel.h`, `uprobe_syscall_executed.skel.h`, x86 register layout, `usdt.h`, raw `__NR_uprobe`/`__NR_uretprobe`, optional shadow-stack `arch_prctl`.
- Integration role: validates low-level kernel mechanics around optimized uprobes, trampoline patching, return-probe behavior, and the new syscall interface semantics.
- Risks: highly architecture- and kernel-feature-specific. It assumes x86_64, may skip shadow stack tests, and the race test is intentionally stress-based.
- Study notes: this file is best read in layers: register semantics, optimized attach behavior, shadow-stack compatibility, race coverage, then misc syscall/error handling.

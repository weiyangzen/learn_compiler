# Research: sources/bpf-next/arch/parisc/kernel/signal.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/signal.c`
- Purpose/integration: Native PA-RISC signal delivery and return path, including rt frame construction/restoration, altstack handling, syscall restart policy, and VDSO trampoline handoff.
- Key symbols/deps/risks/study notes: `sys_rt_sigreturn()`, `setup_rt_frame()`, `handle_signal()`, `do_signal()`, `do_notify_resume()`, `check_syscallno_in_delay_branch()` depend on `ucontext`, `rt_sigframe`, VDSO symbols, ptrace single-step state, and compat hooks from `signal32.h`. Important study notes are that PA-RISC stacks grow upward here, syscall restart depends on delay-slot decoding, and `in_syscall` changes how IAOQ is reconstructed; the code is correctness-sensitive around function descriptors and restart trampolines.

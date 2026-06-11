# Research: sources/bpf-next/arch/mips/kernel/kprobes.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/kprobes.c`
Purpose: MIPS kprobes implementation, including probe preparation, breakpoint handling, single-step emulation via out-of-line slots, and kretprobe trampoline support.

Key symbols/configuration: breakpoint opcodes `breakpoint_insn`/`breakpoint2_insn`, per-CPU `current_kprobe` and `kprobe_ctlblk`, `arch_prepare_kprobe()`, `arch_arm/disarm/remove_kprobe()`, `kprobe_handler()`, `post_kprobe_handler()`, `kprobe_exceptions_notify()`, and trampoline registration in `arch_init_kprobes()`.

Dependencies/integration: depends on MIPS instruction decode helpers (`__insn_has_delay_slot`, `__compute_return_epc_for_insn`, compact-branch tests), notifier-based trap handling (`DIE_BREAK`, `DIE_SSTEPBP`, `DIE_PAGE_FAULT`), and branch-delay-slot semantics.

Risks/study notes: probes are rejected on `ll/sc`, branch delay slots, and compact branches because emulation would be unsafe or unsupported. Delay-slot handling is central: branch probes single-step copied delay-slot instructions and track `target_epc`/`SKIP_DELAYSLOT`.

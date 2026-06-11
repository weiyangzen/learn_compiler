# Research: sources/bpf-next/arch/x86/kernel/kprobes/core.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kprobes/core.c`
- Purpose: main x86 kprobes implementation for probe validation, copied-instruction setup, INT3 handling, instruction emulation, and singlestep/reentry flow.
- Key symbols/config: per-CPU `current_kprobe` and `kprobe_ctlblk`; boostability bitmap `twobyte_is_boostable`; `can_boost()`, `recover_probed_instruction()`, `can_probe()`, `arch_adjust_kprobe_addr()`, `__copy_instruction()`, `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `kprobe_int3_handler()`, `kprobe_fault_handler()`.
- Dependencies/integration: depends on text patching, insn decoder, ftrace locations, KGDB breakpoint coexistence, optprobe recovery hook, CFI trap avoidance, perf text-poke notifications, and special executable instruction-slot allocation.
- Risks/study notes: probe placement rejects exception-generating instructions and some CFI-related sequences; copied RIP-relative instructions are manually rewritten; boosted execution is disabled with preemption or post-handlers; reentry in kprobe paths outside the expected `.kprobes.text` flow escalates to `BUG()`.

# Research: sources/bpf-next/arch/loongarch/kernel/inst.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/inst.c`
Purpose: instruction simulation, safe kernel text read/write/patching, and LoongArch instruction encoding helpers. Important symbols are `simu_pc`, `simu_branch`, `insns_not_supported`, `arch_simulate_insn`, `larch_insn_read/write/patch_text/text_copy`, and generators like `larch_insn_gen_bl`, `larch_insn_gen_b`, `larch_insn_gen_jirl`. Dependencies include `union loongarch_instruction`, fault-safe copy helpers, cache flushes, `stop_machine`, and page permission toggling. Integration role: shared backend for ftrace, jump labels, kprobes, relocation-style text edits, and instruction emulation. Risks/study notes: range checks emit `INSN_BREAK` on failure rather than hard failing upstream; text copy relies on `lockdep_assert_cpus_held()` and per-page RW/ROX transitions, so callers must already serialize CPU hotplug/text mutation.

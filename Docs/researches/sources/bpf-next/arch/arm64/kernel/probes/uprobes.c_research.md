# Research: sources/bpf-next/arch/arm64/kernel/probes/uprobes.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/probes/uprobes.c`
Purpose: arm64 uprobes backend for XOL slot copying, instruction analysis, pre/post single-step state management, abort paths, uretprobe liveness, and return-address hijacking. Key symbols: `arch_uprobe_copy_ixol()`, `arch_uprobe_analyze_insn()`, `arch_uprobe_pre_xol()`, `arch_uprobe_skip_sstep()`, `arch_uretprobe_hijack_return_addr()`, and BRK/single-step handlers. Dependencies: page mapping/cache flush helpers, decoder/simulator layer, single-step APIs, and GCS helpers. Integration: reuses the shared decode/simulate logic but operates on user task state and `current->utask`. Risks/study notes: compat/AArch32 probing is rejected; retprobe hijack explicitly aborts if LR and GCS return address diverge, protecting against invalid non-function-boundary probes.

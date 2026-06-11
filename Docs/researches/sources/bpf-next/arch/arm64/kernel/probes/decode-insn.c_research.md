# Research: sources/bpf-next/arch/arm64/kernel/probes/decode-insn.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/probes/decode-insn.c`
Purpose: classify arm64 instructions for probing, deciding whether they can execute out-of-line, must be simulated, or must be rejected. Key symbols: `aarch64_insn_is_steppable()`, `arm_probe_decode_insn()`, `arm_kprobe_decode_insn()`, and atomic-sequence helper `is_probed_address_atomic()`. Dependencies: instruction-decoder helpers from `asm/insn.h`, kallsyms, exception-region knowledge, and simulation handlers. Integration: central policy layer used by both kprobes and uprobes, with kprobes adding extra rejection for exclusive load/store regions. Risks/study notes: literal loads, exclusive sequences, MOPS, and many system/branch instructions cannot safely execute from XOL slots; atomicity detection depends on nearby symbols and bounded backward scanning.

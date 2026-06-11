# Research: sources/bpf-next/arch/loongarch/net/Makefile

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/net/Makefile`
- Purpose: builds the LoongArch networking arch code.
- Important configuration: only `bpf_jit.o`, gated by `CONFIG_BPF_JIT`.
- Integration: indicates this subtree is currently about BPF JIT support rather than general NIC code.
- Risks/study notes: missing `CONFIG_BPF_JIT` falls back to the interpreter.

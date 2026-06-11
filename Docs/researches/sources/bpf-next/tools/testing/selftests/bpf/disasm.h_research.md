# Research: sources/bpf-next/tools/testing/selftests/bpf/disasm.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/disasm.h`
- Purpose: interface for the eBPF disassembler.
- Important symbols: public string tables `bpf_alu_string` / `bpf_class_string`, callback typedefs, `struct bpf_insn_cbs`, and `print_bpf_insn()`.
- Dependencies/integration: consumed by both kernel-style pretty-printing and userspace helper wrappers.
- Risks/study notes: callback API allows custom symbol/imm rendering, so behavior can vary by caller.

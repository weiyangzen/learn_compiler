# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value_illegal_alu.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_value_illegal_alu.c`
- Purpose: negative tests for illegal ALU operations on map-value pointers, map pointers, flow_keys pointers, and malformed ALU instruction encodings.
- Key symbols: `value_illegal_alu_op_*`, `map_ptr_illegal_alu_op`, `flow_keys_illegal_variable_offset_alu`, and `DEFINE_BAD_OFFSET_TEST` macro emitting raw illegal instructions.
- Dependencies/integration: combines normal helper-driven map lookups with raw `BPF_RAW_INSN` construction from `filter.h`.
- Risks/study notes: separates semantic pointer-arithmetic rejection from pure instruction-encoding rejection; useful for verifier front-end validation coverage.

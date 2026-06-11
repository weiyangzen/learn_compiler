# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kptr_xchg_inline.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kptr_xchg_inline.c`
Purpose: verifies that `bpf_kptr_xchg` gets inlined into expected translated instructions on supported 64-bit architectures. Important symbols are `get_xlated_program()`, expected instructions `BPF_MOV64_REG(BPF_REG_0, BPF_REG_2)` and `BPF_ATOMIC_OP(..., BPF_XCHG, ...)`, and the architecture gate. Dependencies: `kptr_xchg_inline.skel.h` and instruction decoding helpers. Risks/study notes: this is tightly coupled to JIT/translator output shape and intentionally skips unsupported architectures.

# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_instr.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_instr.c`
- Purpose: mixed arithmetic/ALU verifier/JIT sanity tests.
- Important symbols/config: covers add/sub/mul, zero-extension from 32-bit xor, 32/64-bit arithmetic right shifts on immediates and registers, zero-shift edge cases, invalid 64-bit `BPF_END`, and `MOV64` self-copy/copy bounds behavior.
- Dependencies/integration: harness fragment using `.retval` and program-type overrides where range checking matters.
- Risks/study notes: useful for understanding verifier-visible zero-extension and sign behavior after ALU32 ops.

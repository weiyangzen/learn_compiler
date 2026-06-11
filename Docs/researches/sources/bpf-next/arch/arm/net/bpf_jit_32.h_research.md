# Research: sources/bpf-next/arch/arm/net/bpf_jit_32.h

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/net/bpf_jit_32.h`
Purpose: opcode/macro definition layer for emitting ARM instructions used by the eBPF JIT. Important symbols: register IDs (`ARM_R0`...`ARM_PC`), condition codes, raw opcode constants, and constructors like `ARM_ADD_R`, `ARM_MOVW`, `ARM_LDR_R_SI`, `ARM_B`, `ARM_UDF`. Dependencies/integration: consumed directly by `bpf_jit_32.c`; also encodes the chosen undefined instruction pattern for hole filling and validation. Risks/study notes: this is effectively the JIT’s encoding ABI, so any macro bug corrupts generated code globally.

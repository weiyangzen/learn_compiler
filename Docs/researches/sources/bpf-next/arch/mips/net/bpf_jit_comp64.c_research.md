# Research: sources/bpf-next/arch/mips/net/bpf_jit_comp64.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/net/bpf_jit_comp64.c`
- Purpose: 64-bit MIPS eBPF JIT backend. Similar role to the 32-bit file, but uses native 64-bit registers/instructions and a simpler register map.
- Key symbols/config: `bpf2mips64` maps each eBPF register to one MIPS64 register; extra pseudo-registers `JIT_REG_TC` and `JIT_REG_ZX` carry tail-call count and a zero-extension mask. `emit_sext`, `emit_zext`, and `emit_zext_ver` are central because 32-bit ops on MIPS64 sign-extend by default.
- Dependencies/integration: also plugs into `"bpf_jit_comp.h"` and common JIT passes. Uses MIPS64 ISA feature checks (`cpu_has_mips64r2/r6`) to choose instruction forms, plus LL/SC loops for 64-bit atomics and common helpers like `emit_jmp_*`, `emit_atomic_r`, `emit_cmpxchg_r`.
- Risks/study notes: correctness hinges on explicit sign/zero-extension around 32-bit ALU/JMP paths, reinitializing the ZX mask after helper calls, and preserving tail-call count in a caller-saved register when accessed. `JALR_MASK` truncation in `emit_call()` is an ABI/codegen detail worth tracing in the shared header.

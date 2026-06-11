# Research: sources/bpf-next/arch/loongarch/net/bpf_jit.h

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/net/bpf_jit.h`
- Purpose: shared JIT context definitions and low-level emission helpers/macros for the LoongArch BPF JIT backend.
- Important symbols: `struct jit_ctx`, `struct jit_data`, `emit_insn`, immediate-range predicates, offset calculators, extension helpers, `move_addr/move_imm/move_reg`, and branch-emission helpers.
- Dependencies/integration: uses LoongArch instruction encoders from `<asm/inst.h>` and generic BPF/JIT types; included by `bpf_jit.c`.
- Risks: `move_imm()` and offset helpers encode architecture-specific assumptions about sign extension and branch semantics; bugs here fan out into most JIT instructions.
- Study notes: good place to understand why the main JIT code can stay relatively declarative.

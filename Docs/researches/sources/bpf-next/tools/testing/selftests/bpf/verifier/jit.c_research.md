# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/jit.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/jit.c`
- Purpose: JIT-oriented semantic regression tests for ALU operations and branch layout.
- Important symbols/config: cases check shift ops by immediate/register, `ldimm64` lowering behavior, many mul/div/mod combinations in 32/64-bit modes, signed jumps (`JSGT`/`JSLT`), and “torturous jumps” via external fill helpers.
- Dependencies/integration: harness fragment; some cases depend on external filler `bpf_fill_torturous_jumps`.
- Risks: many assertions target backend codegen quirks rather than verifier logic, so failures may be arch/JIT-specific. The torturous-jump cases intentionally stress branch relaxation and padding behavior.
- Study notes: good file for distinguishing verifier acceptance from runtime/JIT correctness checks.

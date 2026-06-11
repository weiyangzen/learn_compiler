# Research: sources/bpf-next/arch/csky/include/asm/ftrace.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/ftrace.h`
- Purpose: csky ftrace ABI declarations.
- Key symbols/config: `MCOUNT_INSN_SIZE = 14`, `HAVE_FUNCTION_GRAPH_FP_TEST`, `ARCH_SUPPORTS_FTRACE_OPS`, `MCOUNT_ADDR`, `prepare_ftrace_return()`.
- Dependencies/integration: consumed by tracing core and `mcount.S`.
- Risks: instruction size constant must match compiler-inserted prologue/call sequence.
- Study notes: small contract header for tracing assembly/runtime.

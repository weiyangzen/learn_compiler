# Research: sources/bpf-next/arch/sparc/include/asm/ftrace.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/ftrace.h`
Purpose: SPARC64 ftrace/mcount declarations. Important symbols: `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `_mcount()`, `HAVE_FUNCTION_GRAPH_FP_TEST`, `ftrace_call_adjust()`, `prepare_ftrace_return()`. Dependencies: `CONFIG_MCOUNT`, `CONFIG_DYNAMIC_FTRACE`, `CC_USE_FENTRY`. Integration role: ties SPARC64 call-site instrumentation into generic ftrace. Risks/study notes: relocation adjustment is identity here, so call-site address encoding is simple compared with some arches.

# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/fpu.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/fpu.h`
- Purpose: declarations and exception-bit definitions for ABI v2 FPU support.
- Key symbols/config: `fpu_libc_helper`, `fpu_fpe`, `save_to_user_fp`, `restore_from_user_fp`, `FPE_*` bits, config-derived enable masks like `IXE_STAT`.
- Dependencies/integration: shared by FPU trap/ctx-switch code.
- Risks: signal classification depends directly on these bit meanings.
- Study notes: separates policy macros from the heavier implementation in `fpu.c`.

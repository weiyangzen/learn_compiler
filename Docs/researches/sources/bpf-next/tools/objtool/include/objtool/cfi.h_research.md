# Research: sources/bpf-next/tools/objtool/include/objtool/cfi.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/cfi.h`
- Purpose: Defines architecture-parameterized call-frame and unwind state structures.
- Important symbols: `CFI_UNDEFINED`, `CFI_CFA`, `CFI_SP_INDIRECT`, `CFI_BP_INDIRECT`, `struct cfi_reg`, `struct cfi_init_state`, `struct cfi_state`.
- Dependencies: Imports arch register numbering via `arch/cfi_regs.h`.
- Integration role: Shared state container used by arch decoders, the generic validator, and ORC emitters.
- Risks: `struct cfi_state.hash` must remain first because `check.c:cficmp()` and hashing intentionally skip it by layout. Field-order changes are therefore dangerous.
- Study notes: `cfi_state` tracks both saved-register locations (`regs`) and transient value provenance (`vals`), enabling the generic x86 stack-state machine to model DRAP and stack-swizzle patterns.

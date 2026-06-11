# Research: sources/bpf-next/arch/sparc/include/asm/psr.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/psr.h`
Purpose: accessors for the SPARC V8 `%psr` and `%fsr` registers on sparc32. `get_psr()`, `put_psr()`, and `get_fsr()` are small asm helpers with required delay `nop`s; `fsr_storage` is external scratch memory. Integration is with low-level interrupt, syscall, and FPU code; risk is architectural hazard timing and the comment that `%fsr` reads trap unless FP is enabled.

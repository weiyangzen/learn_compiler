# Research: sources/bpf-next/arch/arm64/include/asm/exception.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/exception.h`
Purpose: top-level exception handler declarations and small helpers. Key symbols: `disr_to_esr()`, EL1/EL0 sync/irq/fiq/error handler prototypes, `do_*` exception routines, `panic_bad_stack()`. Depends on `esr.h`, `ptrace.h`, and interrupt annotations; integrates as the C-visible exception dispatch surface. Risks/study: `disr_to_esr()` shows how asynchronous error reporting is normalized into ESR-like form.

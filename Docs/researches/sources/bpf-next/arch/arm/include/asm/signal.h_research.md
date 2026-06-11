# Research: sources/bpf-next/arch/arm/include/asm/signal.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/signal.h`
Purpose: ARM signal-set ABI details plus arch work helpers. Key symbols/config: `_NSIG`/`sigset_t`, `__ARCH_UAPI_SA_FLAGS`, `__ARCH_HAS_SA_RESTORER`, and declarations for `do_rseq_syscall()`/`do_work_pending()`. Dependencies/integration: layered over `uapi/asm/signal.h` and `sigcontext.h`; used in signal delivery and syscall-exit paths. Risks/study notes: signal ABI sizing is fixed here; `do_work_pending()` ties thread flags to return-to-user processing.

# Research: sources/bpf-next/arch/arm64/include/uapi/asm/sve_context.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/sve_context.h`
Purpose: shared low-level SVE sizing/layout macros for other UAPI headers.

Important symbols/configuration: scalable vector bounds (`__SVE_VQ_MIN/MAX`, `__SVE_VL_MIN/MAX`), register counts, validity macros, and offset/size macros for Z/P/FFR payloads.

Dependencies/integration: included by ptrace and sigcontext headers; this is not meant for direct standalone userspace use.

Risks/study notes: `__SVE_VQ_MAX` is intentionally much larger than current hardware to preserve forward portability, so static allocations based on it can explode in size.

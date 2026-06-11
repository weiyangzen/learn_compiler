# Research: sources/bpf-next/arch/powerpc/kernel/head_32.h

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/head_32.h`
Purpose: shared 32-bit exception-entry macro layer for physical-mode entry, stack selection, and register frame construction. Important symbols/macros are `EXCEPTION_PROLOG{,_0,_1,_2}`, `COMMON_EXCEPTION_PROLOG_END`, `prepare_transfer_to_handler`, `SYSCALL_ENTRY`, and `START_EXCEPTION`/`EXCEPTION`; they encode SPRG scratch usage, DAR/DSISR capture, VMAP stack overflow redirection, and transition back to virtual mode with `rfi`. Integration is with multiple 32-bit heads (`head_8xx.S`, `head_book3s_32.S`) and trap handlers in C; risk is entirely architectural correctness, especially stack provenance, SPR scratch preservation, and implicit register/CR contracts noted in comments.

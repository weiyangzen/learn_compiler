# Research: sources/bpf-next/arch/alpha/include/asm/pal.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/pal.h`
Purpose: inline wrappers for Alpha PALcode calls, TLB invalidation helpers, and QEMU cserve hooks. Key symbols: `imb`, `draina`, generated `rdps/swpipl/...`, `tbi()/tbia()/tbiap()`, `qemu_get_walltime()` and friends. Depends on PAL op numbers from `uapi/asm/pal.h`. Role: low-level architectural control surface used by MMU, IRQ, timing, and firmware-adjacent code. Risks/study: register constraints/clobbers are hand-written and part of the ABI contract with PAL.

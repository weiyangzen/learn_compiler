# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/ppc_asm.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/ppc_asm.h`
Purpose: userspace wrapper around `<ppc-asm.h>` that defines the subset of kernel assembly macros these tests need. Important items are stack-layout macros, `_GLOBAL*` symbol adapters, exception-table emission via `EX_TABLE`, feature-section shims, and `DCBT_SETUP_STREAMS`. Integration role is central for assembling copied kernel string routines; risk is semantic drift from real kernel macro behavior, especially around alternative instruction sections.

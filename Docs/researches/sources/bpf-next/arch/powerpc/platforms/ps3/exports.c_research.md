# Research: sources/bpf-next/arch/powerpc/platforms/ps3/exports.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/exports.c`
Purpose: exports the underscored LV1 hypercall wrappers for modules using macro expansion over `<asm/lv1call.h>`. There is no logic beyond symbol export generation.

Integration role: pairs with `hvcall.S`; assembly defines `_lv1_*`, this file makes them module-visible. Study note: the macro pattern means the exported API surface is controlled centrally by the header, not manually here.

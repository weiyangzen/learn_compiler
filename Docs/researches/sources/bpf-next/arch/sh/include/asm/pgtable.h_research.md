# Research: sources/bpf-next/arch/sh/include/asm/pgtable.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/pgtable.h`
- Purpose/key symbols: Top-level SH page-table API selection and helpers. Adds sign-extension helpers, physical-address masking by MMU mode, vmalloc bounds, MMU cache/TLB update hooks, and `pte_access_permitted()` logic for classic vs X2TLB permissions.
- Dependencies/integration/risks: Integrates page geometry, PMB/MMU mode, fixmap, `pgtable_32.h`, and cache/TLB update implementations. Risk is permission-model divergence: classic SH conflates read/exec/write more than X2TLB, so callers must not assume x86-like semantics.

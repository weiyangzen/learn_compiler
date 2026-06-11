# Research: sources/bpf-next/arch/powerpc/include/asm/fixmap.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/fixmap.h`
- Purpose: PowerPC fixed virtual-address mapping definitions for early/compile-time virtual slots.
- Important symbols: `enum fixed_addresses`, early debug slots, optional `FIX_KMAP_*`, IMMR slots for `PPC_8xx`/`PPC_83xx`, boot-time bitmap slots `FIX_BTMAP_*`, `FIXADDR_START`, `FIXMAP_*_SIZE`, `__set_fixmap()`.
- Dependencies/integration: depends on page-table types, `map_kernel_page()`, `unmap_kernel_page()`, and generic fixmap helpers from `asm-generic/fixmap.h`; highmem builds consume the `FIX_KMAP` range.
- Risks/study notes: `__set_fixmap()` enforces bounds with `BUILD_BUG_ON` for constant indexes and `WARN_ON` otherwise. PPC64 additionally checks total fixmap size against `FIXADDR_SIZE`.

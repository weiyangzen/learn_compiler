# Research: sources/bpf-next/arch/powerpc/include/asm/rtas-work-area.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/rtas-work-area.h`
- Describes and constrains RTAS “work area” allocations, i.e. firmware-call buffers that must satisfy RTAS addressing rules.
- The public API is `rtas_work_area_alloc()`, `rtas_work_area_free()`, and accessors for raw buffer, size, and physical address. `rtas_work_area_alloc()` is a macro wrapper that enforces compile-time constant size, nonzero size, and a max of `SZ_128K`.
- Dependencies include `linux/build_bug.h`, `linux/sizes.h`, `linux/types.h`, and `asm/page.h`; pSeries-only early reservation is exposed via `rtas_work_area_reserve_arena()`.
- Risks/study notes: allocation is documented as blocking and non-failing, so misuse in nested or atomic contexts would be problematic; the strong compile-time checks indicate callers are expected to know exact buffer sizes upfront.

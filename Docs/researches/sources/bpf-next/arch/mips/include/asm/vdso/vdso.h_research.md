# Research: sources/bpf-next/arch/mips/include/asm/vdso/vdso.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/vdso/vdso.h`
- VDSO-side support for locating the shared time-data page and, optionally, the GIC counter MMIO page.
- Important symbols: `__VDSO_PAGES`, `get_vdso_time_data()`, and `get_gic()`; implementation uses PC-relative tricks for pre-R6 and `lapc` on R6 because ld.so does not relocate the VDSO.
- Risks/study notes: this is relocation-sensitive handcrafted asm; any accidental GOT or absolute relocation use would break the VDSO.

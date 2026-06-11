# Research: sources/bpf-next/arch/powerpc/mm/nohash/kaslr_booke.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/kaslr_booke.c`
Implements BookE KASLR location selection and relocation. It gathers entropy from `linux_banner`, the FDT, timebase, and optional `/chosen/kaslr-seed`; scans reserved regions from `/memreserve/`, `/reserved-memory`, initrd, crashkernel, current kernel image, and DTB; then chooses a 16K-aligned offset within the CAM-mappable linear window via `kaslr_choose_location()` and performs relocation in `kaslr_early_init()`.

Dependencies are FDT/libfdt parsing, crashkernel parsing, memblock-derived limits, `map_mem_in_cams()`, `create_kaslr_tlb_entry()`, `reloc_kernel_entry()`, and linker symbols `_stext`/`_end`. Integration role is the `CONFIG_RANDOMIZE_BASE` BookE implementation, tightly coupled to e500 CAM mapping assumptions and relocatable boot. Risks: entropy quality falls back to weak build/FDT/timebase mixing when `kaslr-seed` is absent, address arithmetic is mostly `u32`/`unsigned long` bounded, and usable-space scanning walks downward in 16K increments which is correct but potentially sparse.

# Research: sources/bpf-next/arch/m68k/kernel/relocate_kernel.S

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/relocate_kernel.S`
- Standalone relocation stub used by kexec: disables MMU according to CPU/MMU type, walks the kimage indirection list, copies pages, flushes caches, and jumps to the new kernel entry.
- Important symbols/config: `MMU_BASE` bit packing, `M68K_FIXUP_MEMOFFSET` records for `virt_to_phys` patching, destination/source/indirection bit tests in each entry.
- Integration/risk/study notes: tightly coupled to `machine_kexec()`’s `cpu_mmu_flags` encoding and kimage list format. High ABI sensitivity: MMU register sequences differ for 68851/030 vs 040/060.

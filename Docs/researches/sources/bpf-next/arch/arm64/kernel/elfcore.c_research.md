# Research: sources/bpf-next/arch/arm64/kernel/elfcore.c

Source group: `group-000731-73a26e393be9`
Grouped report: `Docs/researches/groups/group-000731-73a26e393be9_research.md`

## `sources/bpf-next/arch/arm64/kernel/elfcore.c`
Purpose: extends ELF core dumps with arm64 MTE tag data for VMAs that have `VM_MTE`.

Important symbols/configuration:
- Iteration helper: `for_each_mte_vma`.
- Size/computation: `mte_vma_tag_dump_size()`, `elf_core_extra_phdrs()`, `elf_core_extra_data_size()`.
- Output: `elf_core_write_extra_phdrs()`, `elf_core_write_extra_data()`.
- Tag extraction: `mte_dump_tag_range()`.

Dependencies:
- Requires `system_supports_mte()` from cpufeature state and MTE helpers (`mte_allocate_tag_storage()`, `mte_save_page_tags()`, `page_mte_tagged()`).
- Hooks into generic coredump code via extra program headers of type `PT_AARCH64_MEMTAG_MTE`.

Integration role:
- Adds arm64-specific core-file sections so postmortem tools can reconstruct allocation tags alongside memory bytes.

Risks:
- Tag dumping skips zero-page equivalents and untagged pages by emitting zero-filled gaps; tooling must understand this.
- Depends on `dump_size` page alignment and uses one tag-storage buffer reused across pages.

Study notes:
- The file is conceptually simple: count MTE VMAs, emit extra phdrs, then dump per-page tag storage.

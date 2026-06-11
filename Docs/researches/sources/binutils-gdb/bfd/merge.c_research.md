# Research: sources/binutils-gdb/bfd/merge.c

Source group: `group-000142-803782f022a4`
Grouped report: `Docs/researches/groups/group-000142-803782f022a4_research.md`

## `sources/binutils-gdb/bfd/merge.c`
- Purpose: generic SEC_MERGE deduplication support, mainly for ELF `SHF_MERGE`-style sections. It merges duplicate fixed-size constants or suffix-sharing strings across input sections that share compatible merge characteristics.
- Important symbols/config:
  - Core data structures: `sec_merge_hash_entry`, `sec_merge_hash`, `sec_merge_info`, `sec_merge_sec_info`.
  - Hashing/storage: `hash_blob`, `hashit`, `sec_merge_hash_lookup`, `sec_merge_resize`.
  - Registration and scan: `_bfd_add_merge_section`, `record_section`.
  - Merge algorithms: `merge_strings` for suffix sharing; direct slot assignment for non-strings.
  - Output/lookup: `_bfd_write_merged_section`, `_bfd_merged_section_offset`, `_bfd_merge_sections_free`.
  - Fast offset remap support: `map_ofs`/`map`, `ofstolowbound`, `OFSDIV`.
- Dependencies:
  - BFD/ELF linker data structures from `bfd.h`, `elf-bfd.h`, `libbfd.h`.
  - `objalloc` for bulk hash-table storage and `libiberty` helpers.
- Integration role:
  - Invoked during linking via `bfd_merge_sections`; it rewrites merged output section sizes/content and later remaps input offsets to merged output offsets when relocations or references are adjusted.
  - The representative input section in each merge class becomes the conceptual merged blob owner.
- Risks:
  - Only supports a restricted subset: non-dynamic, non-relocated merge sections with sane `entsize`, alignment, and size.
  - Input offsets are limited to `uint32_t` (`mapofs_type`), so very large mergeable sections are rejected.
  - Unsupported or malformed cases often cause a quiet opt-out rather than a hard failure, which can hide missed optimization.
  - Correctness depends on alignment math, sentinel offset-map entries, and suffix-merge ordering.
- Study notes:
  - The workflow is two-phase: collect all candidate contents into per-class hashes, then assign merged output offsets and build input->output offset maps.
  - String merging is suffix-based, not substring-based; alignment constraints can block suffix folding.
  - `ofstolowbound` is a cache-friendly acceleration structure to avoid binary search in hot remapping paths.

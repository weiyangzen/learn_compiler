# Research: sources/bpf-next/drivers/md/dm-pcache/pcache_internal.h

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/pcache_internal.h`
- Purpose: internal constants, logging macros, metadata header format, and helpers for persistent metadata validation/recovery.
- Important symbols: `struct pcache_meta_header` (`crc`, `seq`, `version`, `res`); `PCACHE_META_INDEX_MAX` defines the two-slot metadata scheme; `pcache_meta_crc()` computes CRC excluding the CRC field; `pcache_meta_seq_after()` handles 8-bit sequence wrap; `pcache_meta_find_latest()` scans mirrored metadata slots and returns the newest valid copy.
- Dependencies: Linux CRC32C, pmem-safe copy helper `copy_mc_to_kernel`, and kernel error-pointer conventions.
- Integration role: foundational ABI for all `dm-pcache` on-media metadata records. Other files treat this as the crash-consistency mechanism for small control structures.
- Risks: `pcache_meta_find_latest()` trusts caller-provided `meta_size`/`meta_max_size` relationships; wrong sizes would mis-scan media. Sequence comparison is wrap-safe only under the usual “distance < 128” assumption. Version is present in the header but not validated anywhere visible here.
- Study notes: this file is the key to understanding persistence semantics: each metadata object is written to alternating slots, then recovered by CRC+sequence rather than in-place updates.

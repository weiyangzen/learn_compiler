# Research: sources/binutils-gdb/gold/merge.cc

Source group: `group-000437-d41193304330`
Grouped report: `Docs/researches/groups/group-000437-d41193304330_research.md`

## `sources/binutils-gdb/gold/merge.cc`

Purpose: implementation of SHF_MERGE section deduplication and input-to-output offset mapping for both fixed-size constants and mergeable strings.

- Important symbols/configuration:
  - `Object_merge_map`: per-object mapping from input section offsets to merged output offsets.
  - `Input_merge_map::add_mapping`: coalesces adjacent mappings, tracks whether entries remain sorted.
  - `get_output_offset`: binary-search lookup after lazy sorting with `std::upper_bound`.
  - `initialize_input_to_output_map<size>`: materializes relocation-friendly offset->address tables, mapping discarded entries to zero.
  - `Output_merge_base::do_output_offset` / `record_input_section`: shared behavior for merge-section outputs.
  - `Output_merge_data`: fixed-size constant merger using a hash set keyed by offsets into accumulated section contents.
  - `Merge_data_hash` / `Merge_data_eq`: dedup via FNV-style hashing plus `memcmp`.
  - `Output_merge_string<Char_type>`: string merger backed by `Stringpool_template`, with specializations for `char`, `char16_t`, `char32_t`.
  - `finalize_merged_data`: assigns final pooled string offsets and backfills per-input-section mappings.
- Dependencies:
  - Relies on `Relobj` APIs such as `decompressed_section_contents`, `get_or_create_merge_map`, `merge_output_offset`, `name`, `section_name`.
  - Uses `Output_section_data` / `Output_file` from `output.h` and `Stringpool_template` from `stringpool.h`.
  - Compression-aware input loading comes through `compressed_output.h`.
- Integration role:
  - This code sits between object-file reading and final layout/writing for mergeable ELF sections.
  - It provides two linked services: deduplicated output data construction and accurate relocation/script mapping from original input offsets.
  - The explicit template instantiations show that target address size affects relocation/address-map helpers, while character width affects string merging.
- Risks:
  - `Output_merge_data::add_constant` uses `realloc`; on failure it overwrites `p_` with `NULL` before `gold_nomem()`, so recovery is impossible by design.
  - In `Merge_data_hash`, the 64-bit path uses `result &= *p++` instead of XOR; that is unusual for FNV-1a and may materially weaken hashing or be a latent bug.
  - Merge-string handling tolerates malformed/null-unterminated tails by warning and truncating semantic processing, which preserves progress but may hide upstream object issues.
  - Alignment preservation for merged strings is best-effort only; misaligned inputs trigger warnings and lose exact alignment semantics.
  - `Object_merge_map` lookup uses a linear scan over `section_merge_maps_`; acceptable if section counts are small, but visibly not optimized.
- Study notes:
  - The central design is “deduplicate now, remember exact source-to-output mapping for relocations later.”
  - Fixed-size constants dedup immediately while ingesting input; strings defer final mapping until pooled offsets are assigned.
  - The code distinguishes “discarded” merged fragments with output offset `-1`, then normalizes them to address `0` for relocation tables.

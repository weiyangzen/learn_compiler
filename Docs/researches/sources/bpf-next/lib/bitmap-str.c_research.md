# Research: sources/bpf-next/lib/bitmap-str.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bitmap-str.c`
- Purpose: string/bitmap conversion helpers for sysfs-style hex masks and decimal/range lists, including user-buffer wrappers.
- Important symbols: `bitmap_parse_user()`, `bitmap_print_to_pagebuf()`, `bitmap_print_bitmask_to_buf()`, `bitmap_print_list_to_buf()`, `bitmap_parselist()`, `bitmap_parselist_user()`, `bitmap_parse()`.
- Dependencies/config: uses `memdup_user_nul`, `memory_read_from_buffer`, `kasprintf`, `_parse_integer`, bitmap primitives, and kernel `%*pb` / `%*pbl` formatting.
- Integration role: user/kernel ABI glue for exporting and parsing large bitmap values, especially sysfs and `bin_attribute` readers.
- Risks: `bitmap_print_to_buf()` is intentionally expensive (`O(nbits)` temp formatting plus slicing); partial list reads can produce syntactically broken fragments; parsing has multiple error modes (`-EINVAL`, `-ERANGE`, `-EOVERFLOW`).
- Study notes: two formats exist: hex chunk parsing from the end (`bitmap_parse`) and list/range parsing with optional `start-end:used/group` region syntax (`bitmap_parselist`).

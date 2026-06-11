# Research: sources/bpf-next/drivers/accessibility/speakup/genmap.c

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/genmap.c`
- Host utility that parses a textual keymap and emits compact C initializer data for `speakupmap.h`.
- Important data paths are `shift_table`, `key_data[MAXKEYVAL][16]`, `get_shift_value()`, and the `main()` loop that parses `modifier... key = speakup_function` syntax, validates conflicts, and auto-duplicates `spk_key`/`spk_lock` bindings for key-up processing.
- Dependencies are host-side helpers from `utils.h` and generated `mapdata.h`. Risks are fixed-size tables, parser brittleness around malformed lines, and emitted ABI coupling: `map_ver` is a hardcoded compatibility marker checked elsewhere.

# Research: sources/bpf-next/drivers/accessibility/speakup/makemapdata.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/makemapdata.c`
- Purpose: userspace code generator that scans kernel headers and Speakup key definitions to emit a `struct st_key_init init_key_data[]` table.
- Important symbols: `get_define()` parses `#define` lines into global `def_name`/`def_val`; `main()` seeds modifier keys, scans `input.h`, `input-event-codes.h`, and `spk_priv_keyinfo.h`, then prints C initializer output.
- Dependencies: local `utils.h` infrastructure (`infile`, `lc`, `key_table`, `add_key`, `find_key`, `open_input`), libc file/string helpers, environment variables `TOPDIR` and `SPKDIR`.
- Integration role: build-time tooling for transforming symbolic key names and Speakup command constants into compiled keymap metadata.
- Risks: parser is intentionally loose and fragile; it assumes simple `#define` shapes, numeric `atoi`-friendly values, and a narrow `symbol + offset` pattern for derived Speakup codes.
- Study notes: output order is hash-table traversal order, not stable source order; both legacy and UAPI input header scans are used to widen key symbol coverage.

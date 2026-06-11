# Research: sources/bpf-next/lib/hexdump.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/hexdump.c`
- Purpose: common hex/binary conversion and formatted hexdump helpers.
- Important symbols: exported digit tables `hex_asc` / `hex_asc_upper`; converters `hex_to_bin()`, `hex2bin()`, `bin2hex()`; formatter `hex_dump_to_buffer()`; logger `print_hex_dump()` under `CONFIG_PRINTK`.
- Dependencies: character classification, unaligned access helpers, formatting helpers like `hex_byte_pack()`, and printk when enabled.
- Integration role: used widely for debug output, parsing hex strings, and serializing binary blobs into printable form.
- Risks: `hex_dump_to_buffer()` silently normalizes unsupported `rowsize` or `groupsize` values; grouped formatting assumes caller-provided buffer is large enough for the desired truncation semantics; printable ASCII classification is locale-free kernel logic.
- Study notes: `hex_to_bin()` is intentionally branchless/data-independent for key-material parsing; `hex_dump_to_buffer()` returns the would-have-been-written length on truncation, matching `snprintf`-style semantics.

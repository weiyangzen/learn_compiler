# Research: sources/binutils-gdb/bfd/verilog.c

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/verilog.c`
- Purpose: BFD backend for Verilog hex memory dump files, supporting address/data emission only.
- Important symbols: global knobs `VerilogDataWidth` and `VerilogDataEndianness`; `verilog_set_section_contents` collects output records into an address-sorted list; `verilog_write_address`, `verilog_write_record`, `verilog_write_section`, `verilog_write_object_contents`; `verilog_mkobject`; `verilog_vec`.
- Dependencies: uses BFD allocators/sections, `safe-ctype` hex helpers, and generic no-symbol/no-reloc/no-link jump tables. Unlike `tekhex`, this file only shows output support; no object probe/read implementation is registered.
- Integration role: lets tools like `objcopy` serialize section data into Verilog memory files, with configurable word width and endian presentation.
- Risks: output-only in this visible code path; section writes are sorted by LMA, not VMA; `verilog_write_record` enforces a fixed small line buffer and assumes max 16 octets per emitted chunk; writes ignore non-alloc/non-load sections and require address alignment to `VerilogDataWidth`.
- Study notes: the key detail is how output formatting changes with width and endianness. Little-endian multi-byte mode reverses byte order within each emitted word, while big-endian mode preserves order and spaces by width.

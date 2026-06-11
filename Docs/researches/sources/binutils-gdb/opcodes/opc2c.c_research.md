# Research: sources/binutils-gdb/opcodes/opc2c.c

Source group: `group-000571-f6d3713cca41`
Grouped report: `Docs/researches/groups/group-000571-f6d3713cca41_research.md`

## `sources/binutils-gdb/opcodes/opc2c.c`
- Purpose: Generator that reads `.opc` description files and emits C decoder code implementing a bytewise dispatch tree plus instruction-specific semantic stubs.
- Important symbols/configuration:
  - `safe_fgets` grows a shared line buffer in `LBUFINCR` chunks to read arbitrarily long source lines.
  - Core data structures:
    - `opcode`: parsed instruction pattern, per-byte masks/bits, syntax/comment text, semantic lines, vary references.
    - `Vary`/`VaryRef`: named variable-bit pattern constraints used to restrict otherwise wildcard bits.
    - `Indirect`: node in the generated 256-way decode tree; states are `T_unused`, `T_op`, `T_indirect`, `T_done`.
  - `process_vary` parses `/** VARY ... */` declarations.
  - `store_opcode_bits` inserts an opcode into the decode trie, honoring “vary” restrictions.
  - `emit_indirect` prints the actual nested `switch (op[n] & mask)` decoder code.
  - `dump_lines` emits extracted variable-field locals, optional trace logging, syntax hooks, and copied semantic C lines.
- Dependencies:
  - Standard C library for parsing and allocation.
  - `libiberty.h` for `lbasename` and `xstrerror`.
  - Input format is entirely driven by conventions in `.opc` source comments and following code blocks.
- Integration role:
  - Build-time tooling, not runtime library code.
  - Bridges declarative opcode pattern files and compiled decoders, including source-line preservation via emitted `#line` directives.
- Risks:
  - Memory allocation via `malloc`/`realloc` is generally unchecked.
  - Large amounts of intentionally leaked memory are acceptable for a short-lived generator but unsuitable as a library pattern.
  - `dump_lines` errors if a named variable spans bytes; the generator reports but still proceeds.
  - Parsing is format-sensitive and comment-driven; slight deviations in `.opc` authoring conventions can misparse silently or generate bad code.
- Study notes:
  - `dbytes` is the number of bytes needed for disambiguation; `nbytes` is full pattern width.
  - Sorting by `(nbytes, id)` before trie insertion helps make decode generation deterministic.
  - The output file structure is: generated header, prefix text block, generated decoder trie, suffix text block.

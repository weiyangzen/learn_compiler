## `sources/binutils-gdb/gas/testsuite/gas/tic54x/all-opcodes.s`

This chunk is a generated-looking opcode coverage matrix for TI C54x `gas`, not hand-written algorithmic code. Its purpose is to exhaustively enumerate valid encodings of store-family instructions across operand classes, shift/immediate variants, and indirect addressing modes so the assembler backend can be validated against a broad syntax/encoding surface.

Important visible symbols and operand spaces:
- Instructions covered here are mainly `STH`, `STLM`, and `STL`.
- Register-like operands include accumulators `A` and `B`, `ASM`, and MMR/immediate-style targets such as `44h`, `45h`, etc.
- Indirect address registers span `AR0` through `AR7`.
- Addressing forms are heavily cross-producted: `*ARn`, `*ARn-`, `*ARn+`, `*+ARn`, `*ARn-0B`, `*ARn-0`, `*ARn+0`, `*ARn+0B`, `*ARn-%`, `*ARn-0%`, `*ARn+%`, `*ARn+0%`, indexed forms like `*ARn(03F58h)`, pre-increment indexed forms like `*+ARn(03F59h)`, and absolute indirect `*(03F5Bh)`.
- Shift/immediate coverage is explicit for signed shift values from `-16` through `15`, e.g. `STH B, -16, *AR0` and `STL A, -16, 4Bh`.
- Comment banners define logical test groups and expected cardinalities, e.g. `STHsmem_I : ... : 256`, `STHxmShift : ... : 512`, `STLM_I : ... : 192`, `STLsmemShift_I : ... : 8448`.

Dependencies and integration role visible from the chunk:
- The file depends on the TI C54x assembler syntax accepted by GNU `gas`, especially parsing of accumulator operands, MMR names, indirect addressing modes, shift fields, and hex constants with `h` suffixes.
- The numbered end-of-line comments act as stable case indices for the testsuite, making it easier to correlate assembler failures with a specific operand combination.
- Group comments encode architectural constraints directly into the test source, such as “Included Indirect Addressing Mode 3 due to Write Operation” and “Skipped Indirect Addressing Modes 12-15 due to MMR access”; this makes the file part test vector set, part executable spec for legal operand combinations.

Risks and maintenance concerns:
- Because coverage is expressed as a huge explicit matrix rather than macros or generation code, it is brittle to manual edits: an omitted line, duplicated case number, or wrong absolute address can silently create gaps or make failures hard to audit.
- The file is only a partial semantic oracle. It verifies acceptance/encoding coverage, but from this chunk alone it does not show expected diagnostics or emitted bytes, so correctness still depends on companion tests elsewhere.
- The chunk starts mid-line (`TH A, 15, *AR3`), confirming this is only a partial view; conclusions should stay limited to store-op coverage patterns rather than the full file’s scope.

Study notes:
- Read the chunk by group banner, not line by line. Each banner defines a Cartesian product over source accumulator, shift range, and permitted addressing modes.
- The most useful patterns here are the architecture-specific exclusions/inclusions in comments; they reveal backend rules more clearly than the repeated opcode rows.
- `STH` covers half-word stores with rich shift/address combinations, `STLM` targets MMR/MMR-indirect forms with reduced legal addressing space, and `STL` expands into both `ASM`-qualified and generic `Smem`/`Smem_I` variants with very large shift-by-address matrices.

# Research: sources/binutils-gdb/opcodes/m68k-opc.c

Source group: `group-000562-18b1e50cbbbd`
Grouped report: `Docs/researches/groups/group-000562-18b1e50cbbbd_research.md`

## `sources/binutils-gdb/opcodes/m68k-opc.c`
- Purpose: defines the Motorola 68k/ColdFire opcode database consumed by GNU opcodes tools. The file is almost entirely declarative: one large `const struct m68k_opcode m68k_opcodes[]` table plus alias metadata.
- Important symbols: `one(x)` and `two(x, y)` pack 16-bit or 2-word opcode/mask patterns into the table format; `m68k_opcodes`, `m68k_numopcodes`, `m68k_opcode_aliases`, and `m68k_numaliases` are the exported lookup surfaces.
- Encoding model: each row carries mnemonic, instruction size in bytes, opcode value, mask, operand-format string, and CPU/ISA feature flags such as `m68000up`, `mcfisa_a`, `m68040up`, `mfloat`, `cfloat`. The operand-format mini-language is not defined here; the file explicitly delegates that to `opcode/m68k.h`.
- Configuration/dependencies: depends on `opcode/m68k.h` for `struct m68k_opcode`, alias struct definitions, operand-format semantics, and CPU feature bitmasks. The comments also encode assembler invariants, especially “all instances of the same mnemonic must be consecutive.”
- Integration role: this table is the shared source of truth for assembler/disassembler matching across many ISA variants: classic 68000-family, CPU32, Fido, ColdFire ISA subsets, MMU (`m68851`), and floating-point families (`mfloat`/`cfloat`).
- Notable local structure: small macro blocks generate related entries, e.g. cache-scope constants for `cinv*`/`cpush*` and `TBL`/`TBL1` for `tbls*`/`tblu*`. The alias table intentionally moves exact mnemonic synonyms out of the primary opcode list to reduce duplication.
- Risks: this is highly maintenance-sensitive data. Ordering errors can break the assembler at runtime; duplicated rows with slightly different operand strings or ISA masks are easy to get wrong; several in-file `FIXME` comments show known looseness in operand validation; large manual tables make accidental overlaps or alias drift plausible.
- Study notes: read this as a taxonomy of ISA coverage rather than executable logic. Useful entry points are grouped instruction families (`add*`, branches, `fmove*`, `pmove*`, ColdFire MAC ops) and the alias table, which reveals which spellings are considered canonical versus compatibility spellings.

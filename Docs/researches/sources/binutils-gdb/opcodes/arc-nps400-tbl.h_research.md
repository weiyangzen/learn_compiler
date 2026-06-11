# Research: sources/binutils-gdb/opcodes/arc-nps400-tbl.h

Source group: `group-000537-0060e932cd29`
Grouped report: `Docs/researches/groups/group-000537-0060e932cd29_research.md`

## `sources/binutils-gdb/opcodes/arc-nps400-tbl.h`
- Purpose: declarative opcode table fragment for the ARC NPS400 extension. It contributes hundreds of `struct arc_opcode` initializers that are later spliced into the global `arc_opcodes[]` table.
- Important symbols/configuration: each entry encodes `mnemonic`, `opcode`, `mask`, `CPU` (`ARC_OPCODE_ARC700` here), instruction class/subclass (`BITOP`, `ARITH`, `DPI`, `DMA`, `BMU`, `PMU`, `CONTROL`, `MISC`, etc.), operand descriptors, and flag classes. Repetition is reduced with local macros such as `ADDB_LIKE`, `ANDB_LIKE`, `DIV_LIKE`, `ADDL_LIKE`, `HASH_P`, `XLDST_LIKE`, and `ASRI_LIKE`.
- Dependencies: heavily depends on operand IDs and flag-class IDs defined elsewhere, especially `RA/RB/RC/LIMM/ZA/UIMM6_20` and the NPS-specific `NPS_*` / `C_NPS_*` symbols visible in `arc-opc.c`. It is not standalone C logic; it is table data meant to be `#include`d into another initializer.
- Integration role: drives assembler matching and disassembler decoding for NPS400-only syntax, including special address-type tokens (`[cm:...]`, `[xa:...]`, `[sd:...]`, `[jid:...]`), 32/48/64-bit encodings, and instruction families spanning bit manipulation, arithmetic, protocol parsing, DMA copies, BMU/PMU resource ops, and atomic exchange forms.
- Risks: correctness is table-order-sensitive for same-mnemonic variants; masks and operand lists are manually maintained and dense, so a single bit/mask mismatch can silently misdecode. There are many near-duplicate forms with optional `.cl`, `.f`, `.na`, `.rd/.wr`, `.x2/.x4`, and zero-register specializations, which makes regression review difficult.
- Study notes: treat it as a data DSL, not algorithmic code. Read by family: short comments document operand syntax, then compare opcode/mask deltas across variants to see which suffix or addressing mode changes which bits. The 48-bit and 64-bit entries are especially relevant for binary-tooling because length is inferred from mask width elsewhere.

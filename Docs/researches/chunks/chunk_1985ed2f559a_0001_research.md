# Chunk Research: chunk_1985ed2f559a_0001

Source path: `sources/linux/arch/powerpc/xmon/ppc-opc.c`
Line range: 1-5815

## Scope

This chunk covers the start of PowerPC xmon opcode metadata. It includes file-level includes and translation macros, the complete `powerpc_operands[]` operand descriptor table, all local operand insertion/extraction helpers used by that table, instruction-form/mask macros, dialect shorthand macros, and the first large portion of `powerpc_opcodes[]` through the middle of major opcode 31 entries. The `powerpc_opcodes[]` table continues after this chunk.

## APIs And Data Exports

- `const struct powerpc_operand powerpc_operands[]`: exported operand descriptor table declared by `ppc.h`. Each entry describes an operand bit mask, shift, optional insert callback, optional extract callback, and `PPC_OPERAND_*` flags. Index macros such as `RA`, `RT`, `BD`, `BO`, `SPR`, `XT6`, and many aliases are defined locally immediately before the corresponding array entry and are used later in opcode operand lists.
- `const unsigned int num_powerpc_operands = ARRAY_SIZE(powerpc_operands)`: exported operand count, derived from the Linux `ARRAY_SIZE` macro.
- `const struct powerpc_opcode powerpc_opcodes[]`: begins in this chunk. Entries have the local documented shape `NAME, OPCODE, MASK, FLAGS, ANTI, {OPERANDS}`. The table is public via `ppc.h`, but this chunk contains only the first portion of the initializer.
- Local helper callbacks are all `static`; their API is the `struct powerpc_operand` callback contract: insertion callbacks receive an instruction word, operand value, `ppc_cpu_t dialect`, and error-message output pointer; extraction callbacks receive an instruction word, dialect, and invalid-output pointer.

## Operand Table Structure

`powerpc_operands[]` starts with a sentinel-like zero entry at index `UNUSED`, used to terminate opcode operand lists. Subsequent entries encode PowerPC operand fields and semantic flags:

- Branch and condition-register operands: `BA`/`BI`, `BAT`, `BB`, `BBA`/`VBA`, `BD`/`BDA`, `BDM`/`BDMA`, `BDP`/`BDPA`, `BF`/`CRFD`/`CRD`, `BO`, `BOE`, `BT`, VLE `BI16`/`BI32`/`BO32`/`B8`/`B15`/`B24`, and `CR`.
- Integer displacement/immediate operands: `D`, `D8`, `DQ`, `DS`, `DXD`, `NDXD`, `IMM20`, `LI`/`LIA`, `SI`, `SISIGNOPT`, `UI`, `UISIGNOPT`, and VLE split immediate operands.
- Register operands: GPR `RA`, `RA0`, `RAQ`/`RAX`, `RAL`, `RAM`, `RAS`, `RB`, `RBS`, `RBX`, `RS`/`RT`/`RD`, FPR `FRA`/`FRB`/`FRC`/`FRS`/`FRT`, vector `VA`/`VB`/`VC`/`VD`/`VS`, and VSX split fields `XT6`, `XTQ6`, `XA6`, `XB6`, `XB6S`, `XC6`.
- Special registers and processor-specific operands: `SPR`/`PMR`/`TMR`, `SPRBAT`, `SPRG`, `TBR`, `FSL`, `FCRT`, and UDI `URT`/`URA`/`URB`/`URC`.
- Optional/default operands are represented either by `PPC_OPERAND_OPTIONAL` flags or by a following sentinel entry carrying an optional value, e.g. `FXM4` uses `-1`, `TBR` defaults to 268, and `SXL` defaults to 1.

The table relies on many local numeric index macros being exactly aligned with initializer order. Aliases intentionally share entries where different instruction forms reuse the same bit layout.

## Helper Control Flow

The callback helpers are mostly small bit-pack/unpack routines, with validation communicated through `*errmsg` on insertion or `*invalid = 1` on extraction:

- Alternate VLE register encodings: `insert_arx`/`extract_arx`, `insert_ary`/`extract_ary`, `insert_rx`/`extract_rx`, and `insert_ry`/`extract_ry` map restricted GPR ranges into compact 4-bit SE encodings.
- Fake same-field operands: `insert_bat`/`extract_bat`, `insert_bba`/`extract_bba`, `insert_rbs`/`extract_rbs`, and `insert_xb6s`/`extract_xb6s` copy one already-encoded operand field into another and reject disassembly if the two fields do not match. These support extended mnemonics such as CR aliases, `mr`, and vector moves.
- Conditional branch hinting: `ISA_V2`, `insert_bdm`, `extract_bdm`, `insert_bdp`, and `extract_bdp` distinguish pre-Power4 y-bit hints from Power4-and-later `a/t` hint bits. `valid_bo_pre_v2`, `valid_bo_post_v2`, and `valid_bo` validate legal BO encodings, including a special extraction mode for dialect `~(ppc_cpu_t) PPC_OPCODE_ANY`.
- `insert_bo`/`extract_bo` and `insert_boe`/`extract_boe` enforce BO legality and reject invalid counter access for some opcode-19 branch forms. `BOE` additionally requires the low hint bit to be clear for `+`/`-` modifier forms.
- Split-field helpers (`insert_dcmxs`, `insert_dxd`, `insert_li20`, `insert_mb6`, `insert_sh6`, `insert_spr`, VLE `insert_vlesi`/`insert_vleui`/`insert_vleil`, and VSX `insert_xt6`/`insert_xa6`/etc.) pack logical operands into non-contiguous instruction bits and reconstruct them for disassembly.
- Negated or non-disassembly-only operands (`insert_dxdn`, `extract_dxdn`, `insert_nsi`, `extract_nsi`, `insert_sci8n`, `extract_sci8n`, `insert_vlensi`, `extract_vlensi`) expose friendly assembler forms while deliberately marking some extractions invalid so the disassembler prefers canonical forms.
- Register constraint helpers (`insert_nbi`, `insert_ral`, `insert_ram`, `insert_raq`, `insert_ras`, `insert_rbx`) enforce update/load range and same-register restrictions that are not representable by plain masks.
- `insert_fxm`/`extract_fxm` implements old versus Power4 `mfcr`/`mfocrf`/`mtocrf` mask behavior, using bit 20 to select the newer single-field form when valid and supported.
- `insert_ls` and `insert_esync` validate `sync`/`wait` L/E operand combinations against dialect bits such as `PPC_OPCODE_POWER4`, `PPC_OPCODE_E6500`, and `PPC_OPCODE_POWER9`.
- `insert_mbe` derives MB/ME rotate-mask bounds from a 32-bit mask by counting transitions; `extract_mbe` always marks invalid because this synthetic mask form should not be chosen during disassembly.

There is no runtime loop over opcode entries in this file. Control flow is table-driven by downstream assembler/disassembler code that walks these arrays and invokes the callbacks through `struct powerpc_operand`.

## Opcode Macro Layer

Lines 2298-3034 define the local DSL used to build opcode words and match masks. The macros encode major opcode fields and form-specific extension fields: `OP`, `OPTO`, `OPL`, `B`, `BD8`, `BD15`, `BD24`, `D`, `DX`, `M`, `MD`, `MDS`, `SC`, `VX`, `VXA`, `VXR`, `X`, `XRC`, `XL`, `XLO`, `XO`, `XSPR`, `XFXM`, `XX2`, `XX3`, `Z`, and many mask variants. They also define branch option constants (`BODNZ`, `BOF`, `BOT`, etc.), condition-bit constants (`CBLT`, `CBGT`, `CBEQ`, `CBSO`), and trap-code constants (`TOLGT`, `TOEQ`, `TOU`, etc.).

The macro layer is stateful in the C preprocessor sense: it depends on operand-table mask macros defined earlier, such as `RA_MASK`, `RB_MASK`, `RT_MASK`, `BO_MASK`, `BI_MASK`, `SPR_MASK`, and VSX/vector masks. Incorrect changes to operand indices or masks can silently alter opcode matching.

## Opcode Table Content In This Chunk

The `powerpc_opcodes[]` entries in this chunk start with major opcode 0/2/3 special and trap-immediate forms, then major opcode 4 vector/SPE/paired-single/APU entries, then major opcodes 7-18 immediate arithmetic/compare/branch/system-call forms, major opcode 19 CR and branch-to-LR/CTR/TAR forms, rotate forms 20-30, and the beginning of major opcode 31 extended integer/load-store/system/special-register forms.

Notable table patterns visible here:

- Entries are ordered for first-match disassembly. More specific aliases and extended mnemonics precede generic forms, e.g. `li` before `addi`, `mr` before `or`, `not` before `nor`, `trap` before generic `tw`, and many branch aliases before generic `bc`/`bclr`/`bcctr`.
- Dialect flags and anti-flags gate support. Local short names such as `PPC`, `PPCCOM`, `POWER8`, `PPCVEC`, `PPCSPE`, `PPCVSX3`, `E500MC`, and `PPCVLE` expand to `PPC_OPCODE_*` bits from `ppc.h`.
- Some identical opcode/mask pairs are deliberately duplicated with different names, operand ordering, or dialects, such as POWER/PPC mnemonic variants, SPE versus AltiVec overlaps under major opcode 4, and embedded versus non-embedded operand ordering for `dcbt`/`dcbtst`.
- Branch hint aliases are split across pre-ISA-v2 and ISA-v2 encodings using `BBOY_MASK`, `BBOAT_MASK`, `BBOATCB_MASK`, `XLBO*` masks, and anti-flags containing `ISA_V2`.
- Special-register move sections contain large explicit SPR maps for 403, 405, 750, 860, BookE, RFMCI, PMR/TMR, Titan, and common PowerPC registers, followed by generic `mfspr`/`mtspr` fallbacks.

## State And Mutability

This chunk defines static constant metadata plus local functions. There is no dynamic state, heap allocation, global mutable variable, locking, or I/O. State is represented as:

- bit fields inside instruction words passed to callbacks;
- dialect feature bits passed as `ppc_cpu_t`;
- error/invalid status through caller-provided pointers;
- compile-time macro aliases and table ordering.

Because `powerpc_operands[]` and `powerpc_opcodes[]` are const arrays, runtime behavior is expected to be deterministic for a given instruction word and dialect.

## Dependencies

- Linux headers: `<linux/stddef.h>`, `<linux/kernel.h>` for standard definitions and `ARRAY_SIZE`, and `<linux/bug.h>`.
- Local headers: `nonstdio.h` and `ppc.h`.
- `ppc.h` supplies `ppc_cpu_t`, `struct powerpc_opcode`, `struct powerpc_operand`, `struct powerpc_macro`, exported declarations, `PPC_OP`, `PPC_OPSHIFT_INV`, all `PPC_OPCODE_*` dialect bits, and all `PPC_OPERAND_*` flags.
- Translation/error strings use the local `_` macro, currently identity-mapped in this file.
- Downstream code outside this chunk must consume the exported tables and honor the operand callback contract.

## Risks

- Table ordering is semantically significant for disassembly. Moving aliases or generic entries can change printed mnemonics even when opcode matching still succeeds.
- Operand index macros are fragile because they are arithmetic over prior macros and initializer order. Adding/removing entries without updating derived indices can corrupt every later operand list.
- Several helpers intentionally mark extraction invalid to suppress synthetic forms. Removing those invalid flags would change canonical disassembly output.
- Dialect checks encode architecture compatibility details, especially branch hint encodings, SPRG access, `sync` L/E values, and special-register aliases. Small mask or flag changes can admit invalid instructions or hide valid ones.
- There is a duplicate local definition of `XWC_MASK` in the macro section. It is textually identical in this chunk, but future edits could accidentally diverge or trigger redefinition warnings depending on build flags.
- Some callbacks write `*errmsg` without checking for a null pointer. The surrounding assembler/disassembler contract must guarantee a valid pointer when insertion validation is needed.
- The source was adapted from binutils/GDB opcode data; local kernel xmon consumers may not exercise all assembler-oriented insertion paths, so dead-looking validation logic may still be contractually important.

## Unresolved Cross-Chunk References

- The `powerpc_opcodes[]` initializer continues beyond line 5815; the final table terminator, remaining major opcode 31 entries, floating-point/VSX/VLE sections, `vle_opcodes[]`, and `powerpc_macros[]` are outside this chunk.
- The actual disassembler or assembler traversal logic that uses `powerpc_operands[]`, `num_powerpc_operands`, `powerpc_opcodes[]`, and callback return values is not present here.
- The exact semantics of `struct powerpc_opcode`, optional operand interpretation, and macro expansion consumers are defined in `ppc.h` and downstream xmon/binutils-derived code, not in this chunk.
- VLE opcode data is referenced by flags and operand definitions here, but the separate `vle_opcodes[]` table starts after the main opcode table and is outside this range.

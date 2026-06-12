# Chunk Research: chunk_88480d36e946_0002

Source path: `sources/linux/arch/powerpc/xmon/ppc-opc.c`
Line range: 5816-7276

## Scope

This chunk is the tail of `ppc-opc.c`. It finishes the main `powerpc_opcodes[]` table, publishes its size, defines the complete `vle_opcodes[]` table and its size, then defines the assembler-oriented `powerpc_macros[]` table and publishes its size. There are no executable functions in this line range; behavior is driven by constant table rows consumed elsewhere.

## APIs And Data Exports

- `powerpc_opcodes[]` is already open before this chunk. Lines 5816-6968 append the final opcode descriptors and close the array. Each row is a `struct powerpc_opcode` initializer with mnemonic, encoded opcode, mask, supported CPU/dialect flags, deprecated flags, and up to eight operand-table indexes.
- `powerpc_num_opcodes` at line 6970 exports `ARRAY_SIZE(powerpc_opcodes)`.
- `vle_opcodes[]` at lines 6976-7206 is a second `struct powerpc_opcode` table for VLE instructions. It uses the same row contract as the main table.
- `vle_num_opcodes` at line 7208 exports `ARRAY_SIZE(vle_opcodes)`.
- `powerpc_macros[]` at lines 7222-7274 is a `struct powerpc_macro` table. Rows map pseudo-instruction names to operand counts, CPU flags, and macro expansion format strings.
- `powerpc_num_macros` at line 7276 exports `ARRAY_SIZE(powerpc_macros)`.

These symbols match extern declarations in `sources/linux/arch/powerpc/xmon/ppc.h`. In this Linux xmon subset, `ppc-dis.c` uses `powerpc_opcodes[]` and `powerpc_num_opcodes`; `vle_opcodes[]` and `powerpc_macros[]` are exported by the header but are not visibly consumed by the in-tree xmon disassembler.

## Main Opcode Table Tail

Lines 5816-6268 continue major opcode 31 entries. The rows cover synchronization and cache/TLB instructions, load/store indexed forms, POWER/PowerPC compatibility mnemonics, HTM transactional-memory instructions, VSX/vector forms, decimal floating-point entries, and architecture-specific variants. Examples include:

- sync-family rows at 5844-5852 with multiple masks and dialect/deprecation combinations for `hwsync`, `lwsync`, `ptesync`, `sync`, `msync`, and `dcs`.
- HTM rows such as `tbegin.`, `tend.`, `tcheck`, `tsuspend.`, `tresume.`, `tabort*`, `treclaim.`, and `trechkpt.`.
- Power9 rows such as `cnttzd`, `mcrxrx`, `darn`, `copy`, `paste.`, `modsd`, `modsw`, `msgsync`, and SLB/RMI-related mnemonics.
- Many paired aliases for POWER/common mnemonics, for example `subfeo`/`sfeo`, `addeo`/`aeo`, `sraw`/`sra`, and floating aliases later in the table.

Lines 6283-6675 cover primary opcodes 32-63: ordinary D-form loads/stores, floating point loads/stores, DS/DQ forms, decimal floating-point, VSX scalar/vector operations, and quad/paired floating-point forms. The chunk then closes with opcode 63 floating-point, decimal floating-point, VSX3 quad-precision, and FPSCR control entries through line 6968.

Ordering is semantically important. The disassembler scans `powerpc_opcodes[]` linearly and returns the first row whose `(insn & mask) == opcode`, whose flags match the selected dialect, and whose operand extractors do not mark the instruction invalid. Rows with exact masks, aliases, or more-specific operand/mask variants must appear before broader alternatives where ambiguity exists.

## VLE Opcode Table

Lines 6972-6974 state that the VLE opcode table has the same format as the main opcode table. Lines 6976-7206 define `vle_opcodes[]`.

The table includes:

- 16-bit `se_*` compact instructions, including system/control instructions (`se_isync`, `se_sc`, `se_blr`, `se_rf*`), register-register arithmetic/logical forms, short immediates, short loads/stores, and short branches.
- 32-bit `e_*` VLE instructions using ordinary PowerPC-like opcode forms with VLE-specific operands, including compare/add/sub/logical immediates, update-form memory instructions, multi-register save/restore variants, branches, CR logical aliases, rotate/shift forms, and one `mtmas1` SPR-style row.
- Simplified conditional branch aliases, where multiple mnemonic names intentionally share encodings and differ by operand presentation or mnemonic convention, such as `e_bge`/`e_bnl`, `e_ble`/`e_bng`, `se_bso`/`se_bun`, and related link variants.

The row encoders rely on VLE-specific macros and operands defined earlier in the file, including `C`, `C_LK`, `SE_R`, `SE_RR`, `SE_IM5`, `SCI8`, `SCI8BF`, `OPVUP`, `OPVUPRT`, `I16*`, `LI20`, `BD24`, `EBD15*`, `BD8*`, and operand indexes such as `RX`, `RY`, `ARX`, `ARY`, `SCLSCI8`, `SCLSCI8N`, `VLEUIMM`, `VLESIMM`, `B8`, `B15`, `BO16`, `BI16`, `BO32`, and `BI32`.

## Macro Table

Lines 7210-7220 introduce `powerpc_macros[]` and explain the expression idiom used in right-shift and rotate emulation. The expression forms such as `(-(%2)!31)&((%2)|31)` intentionally produce zero for shift count zero while avoiding unsupported shift sizes for the underlying rotate-and-mask instruction.

Lines 7222-7274 define macro expansions:

- 64-bit macros under `PPC64`: `extldi`, `extrdi`, `insrdi`, `rotrdi`, `sldi`, `srdi`, `clrrdi`, and `clrlsldi`, with dotted variants where relevant.
- 32-bit/common macros under `PPCCOM`: `extlwi`, `extrwi`, `inslwi`, `insrwi`, `rotrwi`, `slwi`, `srwi`, `clrrwi`, and `clrlslwi`, with dotted variants.
- POWER compatibility aliases under `PWRCOM`: `sli`, `sri`, and dotted variants expanding to `rlinm`.
- VLE macros under `PPCVLE`: `e_extlwi`, `e_extrwi`, `e_inslwi`, `e_insrwi`, `e_rotlwi`, `e_rotrwi`, `e_slwi`, `e_srwi`, `e_clrlwi`, `e_clrrwi`, and `e_clrlslwi`.

The macro table is described as assembler-only. In this repository subset it is still compiled and exported, but no in-tree xmon source references `powerpc_macros[]` beyond the declaration and size symbol.

## Control Flow

This chunk itself has no branches, loops, or function calls at runtime beyond static initialization. The effective control flow is external:

- `print_insn_powerpc()` in `ppc-dis.c` builds a dialect mask from kernel configuration and CPU features.
- It calls a helper that scans `powerpc_opcodes[]` from the first row to `powerpc_opcodes + powerpc_num_opcodes`.
- For each candidate, it checks the opcode/mask match, dialect support, deprecated flags, and operand extractor validity.
- The first valid match supplies the mnemonic and operand descriptors used for printing.

Because the scan is first-match-wins, all table rows in this chunk participate in control flow by their position, masks, flags, and operand descriptors. The exported `vle_opcodes[]` and macro tables would follow analogous table-driven lookup in assembler/disassembler code that uses them, but such consumers are not visible in the inspected xmon subset.

## State And Mutability

All data in this chunk is declared `const`. There is no mutable local or global state, no allocation, and no initialization side effect beyond compile-time constants. Runtime state enters only through consumers: the decoded instruction word, selected dialect flags, CPU feature probes, and operand extraction state used by the disassembler.

The published count variables are also immutable constants. If rows are added or removed, the count symbols update automatically through `ARRAY_SIZE`, so no manual size synchronization is needed.

## Dependencies

This chunk depends on definitions earlier in `ppc-opc.c` and declarations in `ppc.h`:

- `struct powerpc_opcode`, `struct powerpc_macro`, `ppc_cpu_t`, and architecture flag constants such as `PPC`, `PPCCOM`, `PPC64`, `POWER6`, `POWER7`, `POWER8`, `POWER9`, `PPCVSX`, `PPCVSX2`, `PPCVSX3`, `PPCVLE`, `PPCHTM`, `BOOKE`, `E500`, `E6500`, `PPCA2`, `PPC476`, `CELL`, and others.
- Encoder macros such as `OP`, `X`, `XO`, `XRC`, `XRCL`, `XS`, `A`, `Z`, `ZRC`, `XX2`, `XX3`, `XX4`, `XVA`, `XVARC`, `DSO`, `DQX`, `BD*`, `EBD*`, `SE_*`, `SCI8*`, and mask macros such as `X_MASK`, `XO_MASK`, `XX1_MASK`, `XX2_MASK`, `XX3_MASK`, `XRA_MASK`, `XRB_MASK`, `AFRC_MASK`, `OP_MASK`, and many specialized masks.
- Operand table indexes such as `RT`, `RA`, `RA0`, `RB`, `RS`, `FRT`, `FRS`, `FRA`, `FRB`, `VD`, `VA`, `VB`, `XT6`, `XS6`, `BF`, `BFA`, `HTM_R`, `HTM_A`, `SCLSCI8`, `VLEUIMM`, `B8`, `B15`, and the sentinel `0`.
- Linux helper macro `ARRAY_SIZE`, included via the file's Linux headers.

## Risks And Sharp Edges

- Table order is fragile. A broad mask or alias placed before a more-specific row can change disassembly output without changing any executable code.
- Duplicate encodings are intentional in many places, but they depend on dialect flags, deprecated masks, and row order. Examples include compatibility aliases, POWER vs PowerPC mnemonics, conditional branch aliases, and VSX forms with overlapping base encodings.
- Several rows exclude `PPCVLE` in the deprecated field, while `vle_opcodes[]` separately describes VLE encodings. Misunderstanding this split could cause standard PowerPC rows to be selected for VLE contexts or vice versa.
- Operand descriptors are only numeric indexes into `powerpc_operands[]`; a wrong index can make a row assemble/disassemble with plausible but incorrect syntax.
- Some masks include hand-written bit expressions such as `X_MASK|1<<22`, `XMMF_MASK|(3<<14)`, or full constants. These are easy to mis-parenthesize or to change in a way that silently widens/narrows matches.
- `powerpc_macros[]` contains expression strings interpreted by assembler logic outside this Linux xmon runtime. Syntax such as `!` and `<>` is domain-specific to that macro evaluator, not C.
- The file comment says the macro table is assembler-only, but the Linux subset still exports it. Dead-code assumptions should be checked against build/link configuration before removing it.

## Unresolved Cross-Chunk References

- The opening of `powerpc_opcodes[]` and the earlier opcode rows are outside this chunk. Whole-table sorting guarantees and conflicts need earlier chunks to confirm.
- Definitions of most encoder macros, masks, operand indexes, and operand insertion/extraction helpers are outside this chunk. Correctness of each row depends on those definitions.
- The actual behavior of `vle_opcodes[]` is unresolved in this subset because no visible xmon consumer scans that table. Another chunk or file may explain whether VLE disassembly is intentionally unsupported here or wired indirectly elsewhere.
- The assembler macro expansion engine is not in this chunk and does not appear in the inspected xmon files. The semantics of macro format expressions must be resolved from the original binutils/GAS context or any omitted consumer.
- The operand validity checks invoked by the disassembler are outside this chunk. Rows using constrained operands such as `RAS`, `RAL`, `RAQ`, `RTQ`, paired FP operands, VLE branch operands, and HTM operands rely on those extractor functions to reject invalid encodings.

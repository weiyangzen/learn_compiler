## `sources/binutils-gdb/opcodes/mep-desc.c`

This chunk is the generated CGEN descriptor body for the Toshiba/MeP target in `opcodes`. It is data-heavy rather than algorithmic: it publishes the target’s canonical metadata for attributes, register names, hardware kinds, instruction fields, operands, and a large prefix of the instruction catalog. The file header explicitly says “DO NOT EDIT” and “MACHINE GENERATED WITH CGEN”, so its role is to materialize architecture description inputs into tables consumed by assembler/disassembler and related binary tools.

Important visible symbols are the exported descriptor tables and keyword maps:
- Attribute tables: `mep_cgen_ifield_attr_table`, `mep_cgen_hardware_attr_table`, `mep_cgen_operand_attr_table`, `mep_cgen_insn_attr_table`.
- Variant tables: `mep_cgen_isa_table` and `mep_cgen_mach_table`, covering `mep`, `h1`, `c5`, plus coprocessor ISA extensions like `ext_cop1_16` through `ext_cop1_64`.
- Register/keyword maps: `mep_cgen_opval_h_gpr`, `mep_cgen_opval_h_csr`, `mep_cgen_opval_h_cr64`, `mep_cgen_opval_h_cr`, `mep_cgen_opval_h_ccr`, and IVC2-specific variants. These define assembler spelling and numeric encoding for GPRs, CSRs, coprocessor registers, aliases like `$fp/$sp/$gp`, and wide CCR banks.
- Structural tables: `mep_cgen_hw_table`, `mep_cgen_ifld_table`, `mep_cgen_operand_table`, and the partial `mep_cgen_insn_table`. These bind symbolic operands to bitfields, hardware classes, sign/align/address semantics, optional ISA flags, execution slots, and latency.

Dependencies are all on CGEN/binutils infrastructure visible in the includes: `mep-desc.h` and `mep-opc.h` supply target enums and operand/instruction IDs; `bfd.h`, `opintl.h`, `libiberty.h`, and `xregex.h` are standard binutils support headers; CGEN types/macros such as `CGEN_ATTR_ENTRY`, `CGEN_HW_ENTRY`, `CGEN_IFLD`, `CGEN_OPERAND`, `CGEN_IBASE`, `CGEN_ASM_KEYWORD`, and per-table `A(...)` bit helpers drive the schema. Integration-wise, this file is effectively the MeP target database: other opcode/binutils/GDB components can look up encodings, decode fields, print registers, determine whether an insn is relaxable/volatile/alias/optional, and respect machine/slot constraints without hardcoding those rules elsewhere.

The chunk shows several ABI/binary-tooling-relevant patterns worth studying:
- Split and virtual fields are explicit. Examples: `MEP_F_CSRN`, `MEP_F_CRNX`, `MEP_F_24S5A2N`, `MEP_F_CALLNUM`, and IVC2 forms are built from `CGEN_MAYBE_MULTI_IFLD` arrays, so some logical operands are stitched across discontiguous instruction bits.
- Operand metadata carries relocation and address semantics directly, e.g. `PCREL_ADDR`, `ABS_ADDR`, `RELAX`, `SIGNED`, align factors, and label-vs-integer `CDATA_*` classification. This is where branch offsets and aligned immediates become tool-visible.
- Instruction attributes encode behavior for tooling, not just syntax: `RELAXABLE`, `COND_CTI`, `UNCOND_CTI`, `MAY_TRAP`, `VOLATILE`, `NO_DIS`, `ALIAS`, `OPTIONAL_*`, `VLIW_*`, and slot masks like `SLOTS_CORE`, `SLOTS_C3`, `SLOTS_P0`, `SLOTS_P0S`, `SLOTS_P1`.
- The visible instruction set spans scalar core ops, memory ops, control-flow, CSR access, optional bit/mul/div/debug/LDZ/ABS/AVE/MINMAX/CLIP/SAT extensions, and extensive coprocessor/vector forms for C3/P0/P1 slot classes.

Risks and caveats from this chunk:
- Manual edits are unsafe; regeneration will overwrite them.
- Because the logic is table-driven, small descriptor mistakes can systematically break assembly, disassembly, relocation handling, or simulator/GDB understanding across many instructions.
- Alias and `NO_DIS` entries like `dsp0`/`dsp1` mean some instruction names exist only for assembly-side acceptance, not normal disassembly.
- Slot/optional-feature flags are easy places for target mismatches: a wrong `OPTIONAL_CP_INSN`, `MACH_C5`, or slot mask would cause valid code to be rejected or invalid code accepted.
- This is only the first chunk of the file; the instruction table is truncated mid-entry, so conclusions should be limited to the visible prefix.

Study notes:
- Read this as schema output, not hand-authored logic.
- Start from `mep_cgen_operand_table` to understand how syntax maps to bitfields; then use `mep_cgen_ifld_table` for exact bit positions/widths.
- For control-flow and relocation behavior, focus on operand attributes (`pcrel*`, `pcabs*`, aligned immediates) and insn flags like `RELAXABLE`.
- For coprocessor/VLIW work, the key fields are `CPTYPE`, `CRET`, `SLOTS`, and the IVC2/C3/P0/P1-specific register and operand definitions.

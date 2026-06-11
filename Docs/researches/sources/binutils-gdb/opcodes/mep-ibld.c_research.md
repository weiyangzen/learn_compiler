# Research: sources/binutils-gdb/opcodes/mep-ibld.c

Source group: `group-000563-afe0706a0886`
Grouped report: `Docs/researches/groups/group-000563-afe0706a0886_research.md`

## `sources/binutils-gdb/opcodes/mep-ibld.c`

- Purpose: machine-generated instruction builder/extractor for MeP. It provides the encoding/decoding mechanics that convert between `CGEN_FIELDS` and raw instruction bits for assembly, disassembly, and relocation-sensitive operand handling.
- Important symbols/configuration:
  - Low-level generic helpers: `insert_normal`, `extract_normal`, `insert_insn_normal`, `extract_insn_normal`.
  - Because `CGEN_INT_INSN_P` is true, the main path packs instructions into integral values and uses `put_insn_int_value`; the bytewise `insert_1`/`fill_cache`/`extract_1` helpers remain conditional fallback infrastructure.
  - `mep_cgen_insert_operand` and `mep_cgen_extract_operand` are the major generated switch statements for every `MEP_OPERAND_*`.
  - PC-relative operands are encoded/decoded explicitly against `pc`, e.g. `PCREL8A2`, `PCREL12A2`, `PCREL17A2`, `PCREL24A2`.
  - Split-field operands are reconstructed from hi/lo fragments, e.g. `ADDR24A4`, `CODE24`, `UIMM24`, `CRNX`, `CSRN`, IVC2 register forms.
  - Typed accessors/mutators: `mep_cgen_get_int_operand`, `mep_cgen_get_vma_operand`, `mep_cgen_set_int_operand`, `mep_cgen_set_vma_operand`.
  - `mep_cgen_init_ibld_table` wires all handlers into `CGEN_CPU_DESC`.
- Dependencies:
  - Uses `mep-desc.h` enums and field names, `mep-opc.h` field layout definitions, CGEN mode helpers, and binutils diagnostics via `opcodes_error_handler`.
  - Extraction depends on `disassemble_info` only indirectly through `CGEN_EXTRACT_INFO` when more bytes must be fetched.
- Integration role:
  - This is the encoding/decoding contract beneath both assembler and disassembler flows.
  - `mep-dis.c` relies on `extract_operand` through `CGEN_EXTRACT_FN`; assemblers and reloc fixups rely on `insert_operand` and the set/get helpers.
  - The operand switch cases mirror the print switch in `mep-dis.c`; together they define “bit pattern <-> field value <-> rendered syntax”.
- Risks:
  - Many generated transformations are dense and hard to audit manually, especially the repeated `CDISP10*` sign-twiddling expressions.
  - Operand semantics are duplicated across insert, extract, get, and set paths; a generator bug would replicate consistently and be difficult to spot by inspection.
  - PC-relative handling assumes the passed `pc` is correct at encode/decode time; off-by-one/section-base issues would surface here.
  - Some operands are effectively nops in set/get/insert/extract (`R0`, `SP`, fixed CSR names, many IVC2 named accumulators), so their meaning comes from syntax or keyword tables rather than stored field bits.
- Study notes:
  - `insert_normal` and `extract_normal` are the reusable core; the large operand switches mainly compose or postprocess fields.
  - Compare any operand across four places when studying behavior: insert, extract, get, and print.
  - The file is valuable for understanding actual bit placement, especially for packed immediates and MeP VLIW/coprocessor-specific forms.

## `sources/binutils-gdb/opcodes/mep-desc.h`

- Purpose: machine-generated CGEN descriptor header for the MeP target. It defines the architecture-wide enums, limits, attribute layouts, and extern declarations that the assembler/disassembler/build-extract code uses as its shared ABI.
- Important symbols/configuration:
  - `CGEN_ARCH mep`, `CGEN_SYM(s)`, `HAVE_CPU_MEPF`.
  - Instruction geometry: `CGEN_MIN_INSN_SIZE 2`, `CGEN_MAX_INSN_SIZE 4`, `CGEN_INT_INSN_P 1`, `CGEN_INSN_LSB0_P 0`.
  - ISA/machine enums: `MACH_ATTR`, `ISA_ATTR`; these bound `MAX_MACHS`/`MAX_ISAS`.
  - Large generated enum sets for `IFIELD_TYPE`, `CGEN_HW_TYPE`, and `CGEN_OPERAND_TYPE`; these are the numeric contract used by decode/print/build switch statements.
  - Attribute enums/macros for ifields, hardware, operands, and instructions, e.g. `CGEN_ATTR_CGEN_OPERAND_*_VALUE` and `CGEN_ATTR_CGEN_INSN_*_VALUE`.
  - MeP-specific instruction attributes include optional feature bits (`OPTIONAL_*`), control-transfer markers, `MAY_TRAP`, VLIW restrictions, `LATENCY`, `CONFIG`, and `SLOTS`.
- Dependencies: includes `opcode/cgen.h`; declares extern keyword tables (`mep_cgen_opval_h_*`), hardware table, ifield table, and attribute tables consumed by the rest of libopcodes.
- Integration role: this header is the typed schema for the generated MeP backend. `mep-dis.c` and `mep-ibld.c` depend on these enum ordinals and attribute accessors matching the generated opcode tables.
- Risks:
  - It is generated and clearly marked read-only, so any manual edits would be overwritten.
  - Many downstream switches rely on exact enum numbering; regeneration mismatches across generated files would break decode/print/build logic.
  - The huge operand/ifield space includes IVC2/VLIW-specialized entries, so partial support elsewhere can easily leave “known enum, no useful behavior” gaps.
- Study notes:
  - Start here to map operand ids like `MEP_OPERAND_PCREL24A2` or slot ids like `SLOTS_P0S` to later switch cases.
  - `CGEN_INT_INSN_P 1` matters: the builder/extractor paths optimize around integral instruction values rather than bytewise assembly.

## `sources/binutils-gdb/opcodes/mep-dis.c`

- Purpose: machine-generated CGEN disassembler front-end for MeP, plus MeP-specific logic for VLIW packet layouts, ELF configuration selection, and optional IVC2 coprocessor decoding.
- Important symbols/configuration:
  - `UNKNOWN_INSN_MSG` is the fallback text for failed decode.
  - `mep_print_vliw_insns`, `mep_examine_vliw32_insns`, `mep_examine_vliw64_insns` implement packet splitting heuristics for core vs coprocessor instructions.
  - Under `MEP_IVC2_SUPPORTED`, `print_slot_insn` and `mep_examine_ivc2_insns` decode slot-specific packed formats using `SLOTS_ATTR`.
  - `mep_print_insn_set_ivc2_mode` mutates static globals `mep_ivc2_disassemble_p`, `mep_ivc2_vliw_disassemble_p`, and `mep_config_index`.
  - `mep_print_insn` is the MeP-specific dispatcher: it inspects ELF `e_flags`, `SEC_MEP_VLIW`, `EF_MEP_COP_IVC2`, and `MEP_VLIW64` to choose decode mode and ISA bitsets.
  - `mep_cgen_print_operand` is the large operand-to-renderer switch. It maps each `MEP_OPERAND_*` enum to either `print_normal`, `print_address`, `print_keyword`, or special printers like `print_tpreg`/`print_spreg`.
  - `print_insn` is the generic CGEN hash-list decode loop; it validates support, extracts fields, and prints via the per-insn print function.
  - `print_insn_mep` caches `CGEN_CPU_DESC` instances keyed by ISA/mach/endian and is the libopcodes entry point.
- Dependencies:
  - Core binutils interfaces: `disassemble_info`, BFD endianness, ELF headers, section flags, `bfd_lookup_arch`.
  - Generated MeP tables/functions via `mep-desc.h` and `mep-opc.h`, plus CGEN helpers like `CGEN_DIS_LOOKUP_INSN`, `CGEN_EXTRACT_FN`, `cgen_keyword_lookup_value`, `mep_cgen_cpu_open`.
- Integration role:
  - Bridges raw bytes from BFD/disassembler clients into CGEN decode tables.
  - Adapts decode behavior to ELF configuration flags and section metadata instead of using a single static ISA.
  - Provides the printable operand semantics corresponding to the operand encoding rules in `mep-ibld.c`.
- Risks:
  - VLIW and IVC2 packet detection is heuristic and byte-pattern driven; ambiguous encodings are explicitly acknowledged in comments.
  - Static globals and cached descriptors (`mep_ivc2_*`, `cd_list`, `cd`, `prev_*`) make the interface stateful and potentially fragile under concurrent use.
  - Several paths return `0` for unknown decode and then print `*unknown*`; slot-specific unknowns print different ad hoc markers like `*unknown-p0*`.
  - Some comments note hacks for SID/GDB mode switching, which suggests external callers can change behavior outside normal ELF-driven flow.
- Study notes:
  - Read `mep_print_insn` first; it explains when the backend chooses normal core decode, VLIW split decode, or IVC2 slot decode.
  - Then study `mep_cgen_print_operand` together with the operand enum list from `mep-desc.h`; that gives the human-readable meaning of extracted fields.
  - The generic `print_insn` loop is standard CGEN structure: lookup candidate list, mask compare, extract fields, print.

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

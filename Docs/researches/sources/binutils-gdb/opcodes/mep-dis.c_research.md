# Research: sources/binutils-gdb/opcodes/mep-dis.c

Source group: `group-000563-afe0706a0886`
Grouped report: `Docs/researches/groups/group-000563-afe0706a0886_research.md`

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

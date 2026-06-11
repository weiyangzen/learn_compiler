# Research: sources/binutils-gdb/opcodes/frv-dis.c

Source group: `group-000545-e5c7f4ebb481`
Grouped report: `Docs/researches/groups/group-000545-e5c7f4ebb481_research.md`

## `sources/binutils-gdb/opcodes/frv-dis.c`
- Purpose: CGEN-backed FR-V disassembler front-end. It opens/caches a `CGEN_CPU_DESC`, reads instruction bytes, finds the matching opcode entry, extracts fields, and prints mnemonic plus operands.
- Important symbols/configuration: `UNKNOWN_INSN_MSG`, `frv_cgen_print_operand`, `frv_cgen_print_handlers`, `frv_cgen_init_dis`, `print_insn`, `default_print_insn`, and the public entrypoint `print_insn_frv`.
- Operand printing behavior: `frv_cgen_print_operand` is the core switch over `FRV_OPERAND_*`; it routes register-like operands through keyword tables from `frv-desc.h`, immediates through `print_normal`, addresses through `print_address`, special registers through `print_spr`, and relocation-style annotations through `print_at`/`print_hi`/`print_lo`.
- Dependencies: uses BFD/disassembler interfaces (`disassemble_info`, `bfd_get_bits`, `bfd_lookup_arch`), CGEN runtime APIs/macros (`CGEN_DIS_LOOKUP_INSN`, `CGEN_EXTRACT_FN`, `CGEN_PRINT_FN`), and FR-V-specific tables/functions from `frv-desc.h` and `frv-opc.h`.
- Integration role: this is the runtime glue between libopcodes’ generic disassembly framework and FR-V’s generated opcode metadata. It depends on `frv_cgen_init_opcode_table` and `frv_cgen_init_ibld_table`, so decode and operand extraction stay consistent with the builder/extractor logic in `frv-ibld.c`.
- Risks/study notes: descriptor caching is static and not obviously thread-safe. `print_hi`/`print_lo` have unusual formatting semantics where zero prints `hi(0x0)`/`lo(0x0)` and nonzero prints bare hex, suggesting relocation-driven syntax rather than normal immediates. Unknown instructions fall back to `*unknown*` and consume `default_insn_bitsize / 8`, so any descriptor mismatch can degrade disassembly alignment.

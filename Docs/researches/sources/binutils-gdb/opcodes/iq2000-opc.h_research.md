# Research: sources/binutils-gdb/opcodes/iq2000-opc.h

Source group: `group-000554-2044e0283c5a`
Grouped report: `Docs/researches/groups/group-000554-2044e0283c5a_research.md`

## `sources/binutils-gdb/opcodes/iq2000-opc.h`

Purpose: generated public header for the IQ2000 opcode layer. It publishes disassembly hashing policy, instruction enum values, and the `CGEN_FIELDS` payload used during parse/insert/extract/print.

Important symbols/configuration:
- `CGEN_VERBOSE_ASSEMBLER_ERRORS`: requests richer assembler diagnostics.
- `CGEN_DIS_HASH_SIZE 8` and `CGEN_DIS_HASH(buf,value)`: overrides default disassembler hashing to use top two bits of the first byte because top-byte bits vary.
- `CGEN_VALIDATE_INSN_SUPPORTED` plus `iq2000_cgen_insn_supported(...)`: indicates post-hash validation is required for overlapping mnemonics/features.
- `enum cgen_insn_type`: complete generated instruction ID space; `MAX_INSNS` is derived from its tail.
- `struct cgen_fields`: normalized operand storage shared across opcode parsing and bitfield insertion/extraction.

Dependencies:
- Consumed by generated `.c` files and generic CGEN code.
- Relies on `CGEN_CPU_DESC`, `CGEN_FIELDS_BITSIZE`, and related CGEN infrastructure defined elsewhere.

Integration role:
- Defines the ABI between the generated opcode tables and the CGEN framework.
- `struct cgen_fields` is the common state object moved through parsing, encoding, decoding, and pretty-printing.

Risks:
- The enum order is ABI-significant inside generated tables; manual edits would be dangerous.
- `struct cgen_fields` uses `long` broadly, so host-width assumptions matter for large immediates/addresses.
- The disassembly hash is intentionally coarse (`8` buckets), so correctness relies on secondary validation rather than hash uniqueness.

Study notes:
- Use this header as the map for field names referenced in `iq2000-ibld.c` and format tables in `iq2000-opc.c`.
- The presence of both `f_jtarg` and `f_jtargq10`, `f_mask` and `f_maskq10`, etc. reflects parallel ISA families handled in one generated backend.

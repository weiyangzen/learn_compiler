## `sources/binutils-gdb/opcodes/iq2000-ibld.c`

Purpose: machine-generated CGEN operand builder/extractor for IQ2000 instructions. It is the low-level glue between `CGEN_FIELDS` values and encoded instruction bits for both assembly (`insert_*`) and disassembly (`extract_*`).

Important symbols/configuration:
- `insert_normal` / `extract_normal`: generic bitfield pack/unpack helpers with range checking, sign extension, PC-relative handling, and support for both integral and byte-buffer instruction representations via `CGEN_INT_INSN_P`.
- `insert_insn_normal` / `extract_insn_normal`: walk instruction syntax and dispatch operand-specific handlers through `cd->insert_operand` / `cd->extract_operand`.
- `iq2000_cgen_insert_operand` / `iq2000_cgen_extract_operand`: generated switch tables mapping each `IQ2000_OPERAND_*` to field positions and special transforms.
- `iq2000_cgen_get_*_operand` and `iq2000_cgen_set_*_operand`: typed accessors around `struct cgen_fields`.
- `iq2000_cgen_init_ibld_table`: installs handler pointers into `CGEN_CPU_DESC`.

Dependencies:
- CGEN core types/macros from `iq2000-desc.h`, `iq2000-opc.h`, `cgen/basic-modes.h`.
- BFD/disassembler hooks (`bfd_vma`, `disassemble_info`, memory readers).
- Error reporting via `opcodes_error_handler` and translated strings from `opintl.h`.

Integration role:
- Used by GAS/libopcodes to encode parsed operands into IQ2000 machine code and decode instruction words back into semantic fields.
- Complements the opcode/format tables in `iq2000-opc.c`; this file knows where operands live, while `.opc.c` knows which instructions exist.

Risks:
- Generated switch tables are repetitive and easy to desynchronize from the architecture description if regeneration is skipped.
- PC-relative and jump target transforms are architecture-specific and subtle: `OFFSET` uses `(value - pc) >> 2` on insert but reconstructs with `pc + 4` on extract; `JMPTARG*` merge upper PC bits.
- `RT_RS` extraction writes `FLD(f_rd_rs) = FLD(f_rs)` rather than `f_rt_rs`; that looks suspicious in isolation and is worth checking against generator intent.
- Range checks are `long`/`unsigned long` based and explicitly note missing `bfd_vma` support in generic helpers.

Study notes:
- Read `insert_normal` and `extract_normal` first; most operand cases are just parameters into those helpers.
- Pay attention to combined operands like `RD_RS`, `RD_RT`, `RT_RS`; they mirror alias register syntax by copying one logical operand into multiple physical fields.

## `sources/binutils-gdb/opcodes/iq2000-opc.c`

Purpose: machine-generated IQ2000 opcode database. It defines instruction formats, real instruction entries, alias/macro instruction entries, hash functions, and CPU-table initialization.

Important symbols/configuration:
- `CGEN_IFMT` instances such as `ifmt_add`, `ifmt_bgez`, `ifmt_cam36`: bit-layout descriptors listing participating fields and fixed-bit masks.
- `iq2000_cgen_insn_opcode_table[MAX_INSNS]`: canonical instruction set table, each entry pairing syntax, format, and base opcode value.
- `iq2000_cgen_macro_insn_table` and `iq2000_cgen_macro_insn_opcode_table`: alias/pseudo-instruction metadata and parse syntax for assembler-only forms.
- `asm_hash_insn[_p]` / `dis_hash_insn[_p]`: hashing front-ends used to populate mnemonic and decode lookup tables.
- `iq2000_cgen_init_opcode_table`: allocates macro `CGEN_INSN` objects, builds regexes, wires hash callbacks, and records `sizeof(CGEN_FIELDS)`.

Dependencies:
- `iq2000-desc.h` and `iq2000-opc.h` for field/operand enums and CPU descriptor layout.
- `libiberty.h` for `xmalloc`.
- CGEN runtime helpers like `iq2000_cgen_build_insn_regex`.

Integration role:
- Central declarative source for how IQ2000 instructions look syntactically and encode structurally.
- Feeds both assembler parsing and disassembler matching; the builder/extractor file uses the same operand names/fields.

Risks:
- The table contains duplicated mnemonics and Q10/IQ2000 variants with different encodings; correctness depends on external support filtering (`CGEN_VALIDATE_INSN_SUPPORTED` in the header).
- Some aliases intentionally set `NO_DIS`, so assembler-visible forms are not necessarily disassembler outputs.
- Macro instruction initialization heap-allocates `insns` with no visible free in this file; likely acceptable for process-lifetime tables, but it is persistent allocation.
- Large generated tables are hard to audit manually; instruction-order coupling with `CGEN_INSN_TYPE`/`MAX_INSNS` matters.

Study notes:
- Separate “real ISA entries” from “macro/alias entries”; they serve different consumers.
- The `ifmt_*` masks are the fastest way to understand which bits are fixed versus operand-controlled.
- Look for syntax variants like `${rd-rs}` and `${rt-rs}`; they explain why `iq2000-ibld.c` has merged-field operand handlers.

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

## `sources/binutils-gdb/opcodes/kvx-dis.c`

Purpose: hand-written KVX disassembler for Kalray MPPA VLIW bundles. It reads raw bundle syllables, reassembles them into logical instructions by issue slot, decodes operands against architecture-specific opcode tables, prints assembly, and also exposes prologue/epilogue pattern decoding for unwinding.

Important symbols/configuration:
- Bundle steering helpers: `kvx_steering`, `kvx_extension`, `kvx_has_parallel_bit`, `kvx_is_tca_opcode`, `kvx_is_nop_opcode`.
- Global bundle state: `bundle_words`, `bundle_insn`, plus static `insnindex`/`insncount` in `print_insn_kvx`.
- `struct kvx_dis_env env`: lazily initialized architecture context holding opcode tables, register tables, modifier tables, decoded-register maps, and active mode width.
- `kvx_dis_init`: selects tables based on `info->mach`, parses `pretty` / `compact-assembly` options, and records 32/64-bit mode.
- `kvx_reassemble_bundle`: converts parallel syllable stream into issue-slot instructions, associating IMMX extension syllables with ALU/MAU/LSU consumers.
- `decode_insn`: brute-force scans the active opcode table, checks masks/flags, extracts bitfields, applies sign/shift/bias transforms, and classifies operands as register/modifier/immediate.
- `print_insn_kvx`: main disassembler entry point; prints one logical instruction at a time while preserving per-bundle sequencing and branch metadata.
- `decode_prologue_epilogue_bundle`: secondary decoder that identifies stack/frame/return-address patterns for unwind support.
- `print_kvx_disassembler_options`: documents supported `-M` options.

Dependencies:
- BFD disassembler interface (`disassemble_info`, memory readers, styled printing, branch metadata).
- KVX-specific opcode/register/modifier tables from `opcode/kvx.h`, `elf/kvx.h`, and `kvx-dis.h`.
- Uses `startswith`, `assert`, and `opcodes_error_handler`.

Integration role:
- Front-end disassembly implementation for KVX targets in libopcodes/objdump/GDB.
- Also serves unwinder-oriented consumers through `decode_prologue_epilogue_bundle`, not just textual disassembly.

Risks:
- Strong reliance on static mutable globals (`env`, `bundle_words`, `bundle_insn`, `insnindex`, `insncount`, options) makes the decoder non-reentrant and likely not thread-safe.
- `decode_insn` linearly scans the entire opcode table; correctness is prioritized over speed, but decode cost may be high.
- Operand decoding is architecture-version-specific and duplicated across KV3 v1/v2 and KV4 v1 branches; maintenance burden is high.
- Invalid modifier values trigger `goto retry`, restarting search at the next opcode candidate; this is subtle but necessary because opcode masks alone may not disambiguate encodings.
- `print_insn_kvx` emits `"*** invalid opcode ***\n"` inline and resets bundle state aggressively after failure, which could complicate consumers expecting one-line formatting.

Study notes:
- Understand the architecture model first: bundle syllables are not one-to-one with printed instructions.
- `kvx_reassemble_bundle` is the key structural step; `decode_insn` only makes sense after bundle centrifuging is understood.
- The unwinder helper reuses decode logic but adds semantic classification for SP/FP/RA-related instructions.

## `sources/binutils-gdb/opcodes/kvx-dis.h`

Purpose: public header for the KVX disassembler helper layer, especially unwind-oriented bundle decoding.

Important symbols/configuration:
- `KVX_GPR_REG_SP` and `KVX_GPR_REG_FP`: architectural register numbers used by prologue/epilogue recognition.
- `enum kvx_prologue_epilogue_insn_type`: semantic categories such as `ADD_SP`, `ADD_FP`, `GET_RA`, `SD/SQ/SO`, `CALL`, `RET`, `GOTO`, `CB`.
- `struct kvx_prologue_epilogue_insn`: decoded semantic record with immediate and up to three GPR references.
- `struct kvx_prologue_epilogue_bundle`: fixed-capacity collection of up to six recognized instructions from a bundle.
- Prototypes for `decode_prologue_epilogue_bundle` and `parse_kvx_dis_option`.

Dependencies:
- Includes `dis-asm.h` for `bfd_vma` and `disassemble_info`.
- Paired directly with `kvx-dis.c`.

Integration role:
- Exposes the non-textual analysis API used by unwind/prologue consumers.
- Also gives outside callers access to option parsing without needing internal implementation details.

Risks:
- Fixed-size arrays (`insn[6]`, `gpr_reg[3]`) encode assumptions about bundle structure and recognized operand counts.
- Header guard name `_KV3_DIS_H_` is slightly mismatched with file name/architecture family (`kvx`), suggesting historical renaming rather than clean naming.

Study notes:
- This header is small but important: it shows that `kvx-dis.c` is not only a pretty-printer; it is also a semantic decoder for stack-frame analysis.
- The enum names are the quickest guide to which instruction patterns the unwinder currently understands.

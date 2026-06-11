# Research: sources/binutils-gdb/opcodes/kvx-dis.c

Source group: `group-000554-2044e0283c5a`
Grouped report: `Docs/researches/groups/group-000554-2044e0283c5a_research.md`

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

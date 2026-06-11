## `sources/binutils-gdb/opcodes/i386-tbl.h`

This chunk is a dense slice of the i386/x86 opcode description table. Each row is a static instruction record keyed by a mnemonic token like `MN_monitorx`, `MN_vcmpph`, or `MN_vaddbf16`, plus an opcode value, opcode-space selector such as `SPACE_0F` / `SPACE_0F38` / `SPACE_0F3A` / `SPACE_MAP4..7`, an optional sub-opcode or immediate selector, and several fixed-size numeric/bitfield arrays. From the visible naming and repetition, this table is the assembler/disassembler’s machine-readable instruction catalog rather than executable logic.

Important visible symbols/configuration:
- Mnemonic enums: many modern ISA extensions appear here, including `monitorx`/`mwaitx`, `rdpkru`/`wrpkru`, CET/shadow-stack instructions (`incsspd`, `rdsspq`, `saveprevssp`, `endbr64`, `notrack`), user interrupts (`uiret`, `senduipi`), AMX tile ops (`ldtilecfg`, `tileloadd`, `tdpbf16ps`, `ttmmultf32ps`), BF16/FP16/HF8/BF8 vector math and conversion ops, SEV-SNP/RMP ops (`pvalidate`, `rmpupdate`, `rmpquery`, `rmpread`), TDX/SEAM ops (`tdcall`, `seamcall`, `seamret`), APX-like stack ops (`push2`, `pop2`), and compare-and-exchange-add families (`cmp*xadd`).
- Opcode-space selectors are central configuration. The same mnemonic often appears multiple times across legacy and newer map encodings, for example `wrssd` in `SPACE_0F38` and `SPACE_MAP4`, or `urdmsr`/`uwrmsr` in both classic and map7 forms.
- Many compare instructions are exploded into pre-specialized mnemonics (`MN_vcmpeqph`, `MN_vcmpneq_uqph`, `MN_vcmptrue_ussh`) plus generic forms like `MN_vcmpph` / `MN_vcmpsh`; the immediate compare code is embedded directly in the row (`0x00`..`0x1f`).
- The nested operand-pattern arrays vary by instruction arity. Rows with arity `3` or `4` usually carry multiple operand descriptors, while zero-operand system instructions have mostly zeroed descriptors.

Dependencies and integration role:
- This table clearly depends on enum/type definitions not shown here: mnemonic IDs (`MN_*`), opcode-space constants (`SPACE_*`), and the struct layout for these records.
- The numeric feature IDs in the small arrays (`87`, `92`, `97`, `113`, `145`, etc.) appear to be references into another feature/CPU-extension taxonomy defined elsewhere.
- The large boolean/integer arrays appear to encode operand classes, size/width legality, prefix/map constraints, register/memory forms, and feature gating. Downstream encoder/decoder code likely uses these arrays for instruction matching, validation, and printing.

Risks and maintenance concerns visible in this chunk:
- The representation is highly opaque without the struct definition; most semantics are encoded as positional integers rather than named fields.
- There is heavy duplication across width variants, encoding maps, and immediate-specialized compare aliases. That makes drift likely when adding or correcting an instruction family.
- New ISA coverage is broad and mixed together. System instructions, AMX, BF16/FP16, TDX, SEV-SNP, UINTR, and APX-style forms all coexist, so mistakes in one extension can be hard to spot in review.
- Because many rows differ only in one field, table-generation bugs or manual edits could silently create aliasing/overlap issues.

Study notes:
- Treat this as generated or generation-friendly data even though the generator is not visible in the chunk.
- For understanding specific instructions, compare all rows sharing the same mnemonic across maps and widths; the differences expose how the table models encoding variants.
- The BF16/FP16/HF8/BF8 region is especially systematic: arithmetic ops, conversions, compare families, and classify/exponent/mantissa helpers all follow repeatable row shapes.
- The system-instruction region near `rdpkru`, CET, SNP/RMP, TDX, and `wrmsrns` is useful for seeing how the table handles privileged zero-operand instructions versus ModRM-based forms.

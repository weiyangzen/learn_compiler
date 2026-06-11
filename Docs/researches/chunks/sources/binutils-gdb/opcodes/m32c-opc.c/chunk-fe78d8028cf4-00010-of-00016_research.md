## `sources/binutils-gdb/opcodes/m32c-opc.c`

This chunk is a dense declarative slice of the M32C opcode table. Each entry maps a printed instruction form to an operand-template string and an encoding descriptor: the visible pattern is `{{ mnemonic text via `MNEM`/`OP(...)` }}, &ifmt_* , { opcode_bits }`. This is table-driven assembler/disassembler data rather than executable control flow.

Purpose in this chunk:
- Enumerates many operand variants for the same semantic instruction families, especially `max`, `ste`, `lde`, `stc`, `ldc`, `jsri`, `jmpi`, `index*`, `inc`, and `sub`.
- Captures width/signedness/addressing distinctions in the table itself: `.b`, `.w`, `.l`, `QI/HI/SI`, immediate widths, displacement widths, direct vs indirect, and prefixed vs unprefixed register/control-register forms.
- Encodes both textual syntax and binary opcode value in one place, so the assembler/disassembler can match either direction through shared format descriptors.

Important symbols and configuration visible here:
- `MNEM` is the mnemonic anchor; `OP(...)` inserts operand classes and suffix parameters.
- Operand classes are highly granular: `SRC32ANUNPREFIXED`, `DST32RNPREFIXEDQI`, `DSP_16_U8`, `DSP_24_S16`, `IMM_40_QI`, `CR3_PREFIXED_32`, `CR16`, etc.
- Format descriptors (`ifmt_*`) carry the structural encoding contract. Their names encode width, prefixing, source/destination role, addressing mode, and integer type, e.g. `ifmt_xor32_w_16_16_Unprefixed_32_Unprefixed_src32_16_16_An_relative_Unprefixed_HI_dst32_32_16_absolute_Unprefixed_HI`.
- Suffix/control macros such as `OP(X)`, `OP(G)`, and `OP(S)` indicate instruction sub-modes or condition/flag variants baked into the printed mnemonic.

Dependencies and integration role:
- Depends on a larger operand/format-description system defined elsewhere in `opcodes/`: this file assumes `OP(...)` operand renderers/parsers and `ifmt_*` encoding schemas already exist.
- Integrates with M32C assembly parsing and disassembly printing by serving as the authoritative table of legal operand combinations and opcode bit patterns.
- Reuse is explicit: paired instructions often share one format descriptor with only opcode/value direction flipped, e.g. `ste`/`lde` and `stc`/`ldc`, implying the encoder/decoder logic is parameterized by table entry rather than bespoke code.

Notable patterns in this slice:
- `max.b`/`max.w` variants cover immediate, register, absolute, frame-base (`[fb]`), stack-base (`[sb]`), and address-register-relative forms with many displacement widths.
- `ste`/`lde` encode data moves to and from extended address spaces; many `lde` entries reuse `ifmt_ste_*` descriptors, showing the table distinguishes read/write direction via opcode constant and operand order.
- `stc`/`ldc` similarly mirror control-register transfers for 16-bit and 32-bit control-register spaces, including prefixed and unprefixed register banks.
- `jsri` vs `jmpi` differ by call/jump semantics but share many operand families and encoding skeletons.
- `indexws/indexwd/indexw/indexls/indexld/indexl/indexbs/indexbd/indexb` appear as a systematic matrix of related indexed-access opcodes, varying only subtype letter and operand width.
- `sub` entries are especially expansive and appear to reuse format families named `mov32_*`, `xor32_*`, `or16_*`, and `tst32_*`; in this file, mnemonic semantics are table-selected while low-level binary layout is shared across operation families.

Risks and maintenance concerns:
- Extremely high copy/paste risk: one wrong operand token, one mismatched `ifmt_*`, or one hex opcode nibble would silently define an invalid instruction form.
- Semantic drift risk is visible because mnemonic families reuse format descriptors named after other instructions (`sub` using `mov32_*`/`xor32_*`, `lde` using `ifmt_ste_*`). That is probably intentional abstraction, but it makes auditing harder.
- This slice appears to contain repeated `jsri.a ${Dsp-16-u24}[$Dst32AnUnprefixed]` / `jsri.a ${Dsp-16-u24}` entries; without more context it is unclear whether that is intentional duplication or generator artifact.
- Width/prefix mismatches are easy to miss because the only differences across adjacent entries are tiny suffix changes like `U8/U16/U24`, `Prefixed/Unprefixed`, or `HI/QI/SI`.

Study notes:
- Read these tables by aligning three columns mentally: printed syntax, `ifmt_*` name, opcode literal.
- The `ifmt_*` identifier is the best compressed summary of the encoding rule; the comment above each entry is the user-facing syntax.
- Families are organized as operand matrices. To understand one instruction, compare all adjacent variants rather than reading isolated entries.
- For reverse-engineering, use `stc/ldc` and `ste/lde` pairs as examples of how the same encoding schema is reused across opposite dataflow directions.

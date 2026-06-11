## `sources/binutils-gdb/opcodes/m32c-opc.c` (chunk)

This chunk is a dense declarative opcode table for M32C-family instructions. Each entry pairs:
- a tokenized assembly syntax template (`MNEM`, `OP(...)`, literal punctuation/brackets/register text),
- an instruction-format descriptor pointer (`ifmt_*`),
- and a base opcode literal (`{ 0x... }`).

Visible coverage is dominated by `mov.b` / `mov.w` / `mov.l`, then large prefixed `min.*` and `max.*` families. The table enumerates many addressing-mode cross products rather than implementing logic procedurally.

Important symbols and configuration visible here:
- Operand/template macros: `MNEM`, `OP(...)`.
- Addressing/operand classes: `DSP_*`, `SRC*`, `DST*`, `IMM_*`, `R0*`, `An`, `Rn`, `[sb]`, `[fb]`, absolute, indirect, direct.
- Width/signedness is encoded in names: `QI` byte, `HI` word, `SI` long; `U8/U16/U24` vs `S8/S16`.
- ISA mode/prefix selectors appear as mnemonic suffix macros: `${G}`, `${Q}`, `${Z}`, `${S}`, `${X}` and operand classes `Prefixed` / `Unprefixed`.
- Format descriptors are not mnemonic-specific. Many `mov` entries reuse `ifmt_xor*`, `ifmt_tst*`, `ifmt_sbb*`, or `ifmt_not*` descriptors, so the descriptor seems to model bit layout/operand packing, while mnemonic semantics come from the table row/opcode.

Dependencies and integration role:
- This slice depends heavily on predeclared `ifmt_*` metadata and operand-class macros/types not shown in the chunk.
- It likely feeds assembler/disassembler opcode matching and pretty-printing by mapping textual forms to binary encodings and operand layouts.
- The table structure suggests automated or semi-generated maintenance: naming is systematic and encodes source width, destination width, addressing mode, prefix state, and operand type.

Notable patterns in this chunk:
- `mov.*` is exhaustively expanded across direct register, address register, indirect, displacement-relative, `sb`/`fb`, and absolute destinations/sources.
- There are explicit zero/immediate special cases:
  - `mov.*${Z} #0,...`
  - `mov.*${Q} #imm4,...`
  - `mov.*${S} #imm..., ...`
  - generic `mov.*${G} #imm..., ...`
- `min.*` and `max.*` prefixed forms span the same addressing-mode matrix for both word and byte widths, including immediate forms.
- Some opcode rows differ by a single low nibble/byte between related ops, which implies bitfield-packed opcode families.

Risks:
- High maintenance risk from repetition: a wrong signedness (`S8` vs `U8`), prefix tag, or opcode nibble would be hard to spot manually.
- Descriptor-name mismatch risk: changing behavior by assuming `ifmt_xor*`/`ifmt_tst*`/`ifmt_not*` semantics from the symbol name would be unsafe; here they appear to be reused as generic encoding schemas.
- Alias/overlap risk is visible. Example: `mov.b${Z} #0,r0l` appears twice with different descriptors/opcodes (`0x2` and `0xb4`), so multiple encodings for the same assembly spelling may be intentional and need ordering/disambiguation rules elsewhere.
- Truncated chunk means validation logic, table ordering rules, and conflict resolution are not visible.

Study notes:
- Read this file as data, not algorithms. The important unit is the triple: syntax template + `ifmt_*` layout + opcode constant.
- The long `ifmt_*` names are informative: they encode operand width, prefix state, source/destination addressing mode, and signedness.
- When tracing one instruction family, compare neighboring rows; the naming and opcode deltas expose the encoding scheme faster than reading isolated entries.
- Pay special attention to `Prefixed` vs `Unprefixed` and `SB_relative` vs `FB_relative`; those distinctions drive much of the table explosion.

## `sources/binutils-gdb/opcodes/i386-tbl.h`

**Purpose**
This chunk is a dense slice of the x86/i386 opcode metadata table. It declaratively lists instruction forms rather than executable logic: SSE2/SSE3/SSSE3/SSE4.x, VMX, XSAVE, AES/PCLMUL, and early AVX `v*` forms all appear here. The table is effectively an instruction-schema database keyed by mnemonic enum plus opcode encoding details.

**Important symbols / configuration visible**
Each entry follows a stable structural pattern:
- `MN_*` mnemonic enums such as `MN_movsd`, `MN_pshufd`, `MN_vmwrite`, `MN_aesenc`, `MN_vaddps`.
- Opcode values like `0x58`, `0xc2`, `0x01c8`, sometimes with embedded selector values (`0x08 | 0`, `0x0c | 1`).
- Opcode-space selectors such as `SPACE_BASE`, `SPACE_0F`, `SPACE_0F38`, `SPACE_0F3A`, `SPACE_MAP4`.
- A small numeric field after the opcode-space that is often `None`, but sometimes a ModRM extension / fixed immediate selector (`1`, `3`, `6`, `7`, `0x00`, `0x11`).
- Several fixed-size numeric arrays after that; from the repetition they clearly encode per-form flags, feature gating, and operand descriptors. Exact field names are not visible in the chunk, but the pattern is consistent.

Visible instruction families:
- SSE2 scalar/packed FP: `movlpd`, `movsd`, `sqrtpd`, `sqrtsd`, `ucomisd`, `unpck*pd`, conversion ops.
- Integer/vector shuffles and packs: `pshufd`, `pshufhw`, `pshuflw`, `packusdw`.
- SSSE3/SSE4.x: `phadd*`, `phsub*`, `pmaddubsw`, `pabs*`, `blend*`, `round*`, `ptest`, `pmovsx*`, `pmovzx*`, `pextr*`, `pinsr*`, string-compare `pcmp*`.
- VMX/system: `vmcall`, `vmlaunch`, `vmresume`, `vmread`, `vmwrite`, `vmxon`, `invept`, `invvpid`, `invpcid`, `monitor`, `mwait`.
- State-management: `xsave`, `xrstor`, `xgetbv`, `xsetbv`, `xsaveopt`.
- Crypto: `aesenc`, `aesdec`, `aesimc`, `aeskeygenassist`, `pclmulqdq`.
- AVX forms: many `v*` arithmetic/logical/compare/broadcast instructions with 3-operand encodings.

**Dependencies**
This chunk depends heavily on definitions outside the chunk:
- Mnemonic enum definitions for all `MN_*`.
- Opcode-space constants like `SPACE_0F38`.
- The underlying entry struct layout that gives meaning to the numeric arrays.
- Likely feature-bit enums for the second/third fixed arrays.
Because those definitions are absent, the arrays should be read as encoded metadata, not hand-parsed semantically from this chunk alone.

**Integration role**
This is likely on the hot path for assembler/disassembler/opcode-selection code generation:
- It distinguishes legacy, map-extended, and VEX/AVX encodings.
- It models multiple forms of the same mnemonic as separate rows.
- It carries feature gating inline, which is necessary for rejecting unsupported instructions and selecting correct encodings.
- It captures operand-shape differences that are subtle but ABI/tooling-relevant, especially for scalar vs packed FP, immediate-controlled forms, ModRM-group opcodes, and 32-bit vs 64-bit variants.

The AVX section is especially important: visible `vadd*`, `vsub*`, `vmul*`, `vdiv*`, `vand*`, `vor*`, `vxor*`, `vblend*`, `vbroadcast*`, and `vcmp*` rows show how the table expands legacy SSE instructions into distinct 3-operand VEX forms.

**Risks**
- The table is highly non-self-describing in this generated/flattened form; a single wrong integer can silently corrupt encoding/decoding.
- Duplicate mnemonics with tiny numeric differences are easy to mis-edit, especially compare/blend/extract/insert families.
- Feature gating appears embedded per row; mismatches could expose instructions on the wrong ISA level.
- Map/space confusion is a real hazard here: `SPACE_0F`, `SPACE_0F38`, `SPACE_0F3A`, and `SPACE_MAP4` coexist, sometimes for related mnemonics.
- VMX/XSAVE/AES/PCLMUL rows are architecturally sensitive; mistakes would affect binary tooling correctness, not just pretty-printing.

**Study notes**
- Read this as a declarative ISA matrix, not ordinary C logic.
- Start by grouping rows by mnemonic family and opcode space; the repeated shapes become easier to decode.
- Compare legacy SSE rows against corresponding AVX `v*` rows to understand how operand count and encoding-space fields change.
- The compare instructions (`vcmp*`) are good anchors for understanding the “same opcode, different immediate selector” pattern.
- System instructions (`vm*`, `xsave*`, `monitor/mwait`) show that this table covers far more than SIMD; it is a general opcode registry.

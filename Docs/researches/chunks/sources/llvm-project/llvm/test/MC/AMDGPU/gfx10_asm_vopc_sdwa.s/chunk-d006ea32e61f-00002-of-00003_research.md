## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s`

This chunk is part of an LLVM MC AMDGPU assembler test for GFX10 VOPC SDWA compare instructions. It is a generated-style `.s` test corpus: each assembly instruction is followed by `FileCheck` expectations for successful encodings in one wavefront mode and expected diagnostics in the other.

Important visible symbols and configurations:
- Instructions under test are `v_cmp_*_sdwa` forms, including signed/unsigned integer compares, floating compares, `class` compares, and boolean-like `f`/`t` predicates.
- The test distinguishes `W32` and `W64` check prefixes, validating wave32 versus wave64 operand legality.
- Destination operands alternate between scalar single registers such as `s6`, `s8`, `s100`, `vcc_lo` and scalar register pairs such as `s[6:7]`, `s[8:9]`, `s[100:101]`, `vcc`.
- Source operand variations include VGPRs (`v1`, `v2`, `v255`), SGPRs (`s1`, `s101`), special registers (`vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, `exec_hi`), SDWA selectors (`BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, `DWORD`), sign extension via `sext(...)`, and float modifiers `-vN` and `|vN|`.
- Expected encodings are byte arrays such as `[0xf9,0x04,0x10,0x7d,...]`; the later bytes vary with destination register, source register, selector, and modifier encoding.

Dependencies and integration role:
- This is consumed by LLVM’s lit/FileCheck test infrastructure through check-prefix comments such as `// W32:` and `// W64-ERR:`.
- It exercises the AMDGPU MC assembler/parser/encoder and operand validation logic for VOPC SDWA instructions on GFX10.
- The file functions as ABI/binary-tooling coverage: it locks exact machine-code encodings and exact rejection behavior for wave-size-specific operand classes.

Behavioral pattern in this chunk:
- Many instructions are valid in `W64` when the destination is a 64-bit scalar pair or `vcc`, and invalid in `W32`.
- Corresponding single-lane destinations such as `s6` or `vcc_lo` are valid in `W32` and invalid in `W64`.
- Some `vcc` cases in `W32` expect `operands are not valid for this GPU or mode`, while most invalid cases expect `invalid operand for instruction`; this distinction is part of the tested diagnostic surface.
- Floating-point compare variants accept visible negation/absolute modifiers in the encoded expectations, while integer compare variants mainly test `sext(...)` and SDWA selectors.

Risks:
- The file is highly repetitive and encoding-sensitive; manual edits are prone to off-by-one opcode/operand-byte mistakes.
- Changing AMDGPU operand validation can break either success encodings or exact diagnostic text/prefix expectations.
- Because this is a chunk, the visible first and last lines are truncated, so RUN lines, target options, and full test scope are not visible here.
- Large generated-style tests can mask missing coverage if only one repeated pattern is updated and related instruction families are left stale.

Study notes:
- Treat this as a table of assembler contracts rather than ordinary hand-written assembly.
- Compare adjacent instruction blocks to learn which byte positions correspond to predicate opcode, destination encoding, source register encoding, SDWA selector, and source modifiers.
- The key semantic axis is wavefront mode: `W32` expects 32-bit mask destinations, while `W64` expects 64-bit mask destinations.
- When modifying AMDGPU SDWA parsing or encoding, rerun the relevant MC tests and inspect both encoding deltas and diagnostic-class deltas.

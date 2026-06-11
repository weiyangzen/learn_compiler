## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopc.s`
Purpose: assembler encoding test for GFX8/Tonga scalar compare-class instructions and adjacent scalar control ops in the `SOPC` opcode space. It checks that `llvm-mc -triple=amdgcn -mcpu=tonga -show-encoding` emits exact bytes for many operand forms.

Important symbols/configuration:
- Auto-generated `FileCheck` assertions from `utils/update_mc_test_checks.py`; the file is data-heavy and intended to be mechanically regenerated.
- Instruction families covered: `s_bitcmp0_*`, `s_bitcmp1_*`, `s_cmp_*` for signed/unsigned 32-bit and 64-bit variants, plus `s_set_gpr_idx_on` and `s_setvskip`.
- Operand coverage is broad: SGPRs (`s1`, `s101`, `s[2:3]`, `s[100:101]`), special scalar aliases (`exec[_hi/_lo]`, `flat_scratch[_hi/_lo]`, `m0`, `tba[_hi/_lo]`, `tma[_hi/_lo]`, `ttmp11`, `vcc[_hi/_lo]`), and pseudo-source condition operands (`src_execz`, `src_scc`, `src_vccz`).
- Literal constants exercise inline-constant encodings (`-1`, `-4.0`, `0`, `0.5`) and full literal fallback via `0xff` followed by little-endian 32-bit payload bytes.

Dependencies/integration role:
- Depends on LLVM MC’s AMDGPU assembler, operand parser, register alias tables, inline-constant tables, and encoder for GFX8.
- Serves as a regression net for operand-class resolution: 32-bit vs 64-bit scalar sources, special-register aliases, literal encoding, and pretty-print canonicalization such as `gpr_idx(...)`.

Risks:
- Because the checks are auto-generated and exhaustive, hand edits are easy to desynchronize from the real encoder.
- The file mixes true compares with control-like ops (`s_set_gpr_idx_on`, `s_setvskip`), so opcode-space refactors can break unexpected lines.
- Canonical printed forms matter: some inputs are normalized in `CHECK`, so parser and printer bugs can hide unless both directions are understood.

Study notes:
- The third byte distinguishes many opcode families (`0x0c`..`0x13` etc.); compare rows across otherwise identical operands to see opcode numbering.
- For 64-bit forms, register pairs are encoded by the low SGPR index of the pair.
- `s_set_gpr_idx_on` is useful for seeing how a raw bitmask immediate is rendered back as `gpr_idx(SRC0,...)`.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopk.s`
Purpose: encoding test for GFX8 `SOPK` scalar instructions, where a scalar destination/source register is paired with a 16-bit immediate or encoded hardware-register selector.

Important symbols/configuration:
- Same `llvm-mc` + `FileCheck` pattern, targeting `-mcpu=tonga`.
- Covered instructions include arithmetic/control (`s_addk_i32`, `s_mulk_i32`, `s_movk_i32`, `s_cmovk_i32`), compare-immediate variants (`s_cmpk_*`), branch-like `s_cbranch_i_fork`, and register access ops (`s_getreg_b32`, `s_setreg_b32`, `s_setreg_imm32_b32`).
- The immediate field is exercised with both `0x3141` and `0xc1d1`, showing raw 16-bit little-endian placement in the first two bytes.
- Register coverage again stresses alias handling: `exec_hi/lo`, `flat_scratch_hi/lo`, `m0`, `tba_hi/lo`, `tma_hi/lo`, `ttmp11`, `vcc_hi/lo`, ordinary SGPRs, and 64-bit SGPR pairs for `s_cbranch_i_fork`.
- `s_getreg_b32` / `s_setreg_b32` demonstrate canonical printing of packed hardware-register selectors: `0x3141` becomes `hwreg(HW_REG_MODE, 5, 7)`; noncanonical `0xc1d1` stays numeric-like `hwreg(17, 7, 25)`.

Dependencies/integration role:
- Exercises AMDGPU SOPK encoder logic, SGPR/register-pair operand validation, immediate packing, and hardware-register pretty-printing.
- Important for assembler/disassembler ABI stability because these instructions embed compact immediate/control fields instead of literal extensions.

Risks:
- Signedness/canonicalization can be subtle: the same opcode family may print differently depending on operand class and printer rules.
- `s_cmpk_*` variants split signed/unsigned and strict/non-strict comparisons across nearby opcodes; off-by-one opcode bugs would fit this file’s failure pattern.
- Hardware-register selector decoding is packed-bit logic; printer regressions can change readable `hwreg(...)` output without changing bytes.

Study notes:
- Compare `s_movk_i32` vs `s_cmovk_i32` vs `s_cmpk_*` rows to map opcode-byte families.
- `s_setreg_imm32_b32` is the only 8-byte form here: 4-byte instruction header plus trailing 32-bit immediate payload.
- `s_cbranch_i_fork` is a good example of a SOPK instruction taking a 64-bit SGPR pair operand rather than a simple SGPR.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_sopp.s`
Purpose: encoding test for GFX8 `SOPP` scalar control-flow and side-effect instructions, primarily branch/control instructions carrying a 16-bit immediate field or no operands.

Important symbols/configuration:
- Instructions covered: unconditional and conditional branches (`s_branch`, `s_cbranch_*`), program termination (`s_endpgm`, `s_endpgm_saved`), synchronization/cache ops (`s_barrier`, `s_icache_inv`, `s_waitcnt`, `s_wakeup`), control-state updates (`s_sethalt`, `s_setkill`, `s_setprio`, `s_sleep`), messaging (`s_sendmsg`, `s_sendmsghalt`), tracing/traps, perf-level controls, and GPR-index mode controls.
- Immediate tests use both `12609/0x3141` and `49617/0xc1d1`, verifying raw 16-bit payload encoding.
- Several lines validate assembler pretty-print canonicalization rather than just byte layout:
  - `s_set_gpr_idx_mode 0xF` prints as `gpr_idx(SRC0,SRC1,SRC2,DST)`.
  - `s_waitcnt 0x3141` prints decoded wait counters (`vmcnt`, `expcnt`, `lgkmcnt`).
  - `s_sendmsg` inputs are printed back as decimal immediates.

Dependencies/integration role:
- Depends on AMDGPU MC parsing/encoding plus pretty-printers for waitcnt, GPR index mode, and message/control immediates.
- Acts as a compact regression suite for control-transfer and machine-state instructions that are especially sensitive to opcode-number drift.

Risks:
- This file checks decoded textual forms, not just raw bytes, so printer changes can fail tests even when encoding is unchanged.
- `s_endpgm` is tested both operandless and with explicit immediates, which can expose parser ambiguity around optional operands.
- `s_waitcnt` decoding is packed-field logic and historically easy to regress when wait counter semantics evolve.

Study notes:
- The low 16 bits generally carry the immediate/control payload; the high halfword identifies the specific SOPP opcode.
- Group the `s_cbranch_*` rows together to understand how LLVM maps scalar condition sources (`scc`, `vcc`, `exec`, debug flags) onto adjacent opcodes.
- `s_set_gpr_idx_mode` and `s_set_gpr_idx_off` pair naturally with the `s_set_gpr_idx_on` coverage in the SOPC file.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_vintrp.s`
Purpose: encoding test for GFX8 vector interpolation instructions used by the AMDGPU frontend/pixel pipeline path.

Important symbols/configuration:
- Covered instructions: `v_interp_mov_f32`, `v_interp_p1_f32`, and `v_interp_p2_f32`, all printed in canonical `_e32` form.
- Operand space is intentionally varied across:
  - destination/source VGPR extremes (`v5`, `v255`, `v1`);
  - parameter selectors (`p0`, `p10`, `p20`);
  - attribute channels (`attr0.x/y/z/w`, `attr1.x`, `attr31.x`, `attr32.x`).
- The checks show that attribute index and channel are packed into the first two bytes, while the opcode/destination live in the latter bytes.

Dependencies/integration role:
- Exercises AMDGPU parser support for interpolation-specific syntactic sugar (`pN`, `attrM.channel`) and the encoder for VINTERP e32 instructions.
- Useful as a focused regression suite for graphics-pipeline operand parsing, separate from generic VALU tests.

Risks:
- Attribute/channel packing is dense; boundary cases like `attr31` and `attr32` are exactly where bitfield width mistakes show up.
- Canonical `_e32` printing means the test also locks down mnemonic normalization, not just encoding.
- `p` operands are special syntax rather than plain registers, so parser regressions may fail before encoding is reached.

Study notes:
- `v_interp_mov_f32` uses parameter selectors directly; `v_interp_p1_f32`/`p2_f32` consume a VGPR source instead.
- The `attr0.x` through `attr0.w` sequence is the clearest way to see channel-bit movement.
- Comparing `attr31.x` to `attr32.x` is the key boundary check for attribute-number encoding.

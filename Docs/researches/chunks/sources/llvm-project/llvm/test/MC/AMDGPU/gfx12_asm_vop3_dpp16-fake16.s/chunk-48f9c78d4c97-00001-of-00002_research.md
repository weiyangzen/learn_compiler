## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s`

**Purpose:** This is an LLVM MC assembler test for AMDGPU `gfx1200` VOP3 DPP16 encodings with `-real-true16` disabled, i.e. the “fake16” mode. It checks both successful encodings and expected diagnostics for invalid operand forms.

**Important configuration:** The `RUN` lines invoke `llvm-mc` with `-triple=amdgcn`, `-mcpu=gfx1200`, and both `+wavefrontsize32` and `+wavefrontsize64`. `FileCheck` prefixes split expected results into `GFX12`, `W32`, `W64`, and corresponding `*-ERR` checks. `not llvm-mc` is intentional because the file includes invalid cases; stderr runs use `--implicit-check-not=error:` so only expected errors are allowed.

**Important tested syntax:** The chunk covers many `_e64_dpp` VOP instructions and aliases, including arithmetic, min/max/median, SAD/MSAD, bit operations, fp8/bf8 conversion, packed conversion, dot2, carry-out forms, and IEEE-style minimum/maximum variants. It exercises DPP controls such as `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`.

**Operand coverage:** The cases vary VGPR, SGPR, special registers (`vcc`, `exec`, `ttmp`, `null`, `src_scc`), literals/immediates (`10`, `-1`, `0.5`, `2.0`, `0`), modifiers (`abs`, `neg`, combined `-|...|`), `clamp`, `mul`, `div`, `byte_sel`, and `op_sel`. Wavefront-specific tests verify that carry/condition operands use single SGPR-like operands in W32 and SGPR pairs like `s[12:13]`/`vcc` in W64.

**Dependencies and integration role:** The file depends on `llvm-mc`, `FileCheck`, and AMDGPU MC parser/encoder support. It is part of LLVM’s MC test suite and serves as ABI/binary-tooling regression coverage for emitted instruction bytes and assembler diagnostics on gfx12 DPP16 encodings.

**Risks and study notes:** This is highly encoding-sensitive: small parser, operand-class, or TableGen changes can alter byte sequences or diagnostic selection. The repeated pattern makes it easy to miss one divergent case, especially around W32/W64 carry operands, `op_sel` legality, source modifiers, and alias printing. The provided chunk is partial and ends at `v_max`, so conclusions should be limited to visible cases only.

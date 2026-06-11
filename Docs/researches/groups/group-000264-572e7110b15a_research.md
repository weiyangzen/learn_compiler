## `sources/binutils-gdb/gas/testsuite/gas/riscv/zbkx.s`
Purpose: minimal positive GAS testcase for RISC-V `Zbkx` crossbar permute mnemonics. Symbols/config: only `target`; exercises `xperm4` and `xperm8` on integer regs. Dependencies/integration: depends on the RISC-V opcode table and extension gating for `Zbkx`; likely paired with expected disassembly/encoding checks elsewhere. Risks/study: tiny surface area, so it proves mnemonic acceptance but not operand errors or aliasing behavior.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zca.s`
Purpose: broad positive coverage for `Zca` compressed integer instructions and near-equivalent base forms. Symbols/config: `target` plus many compressed ops (`c.li`, `c.lw`, `c.ldsp`, `c.addi16sp`, branches/jumps, `c.ebreak`), including explicit immediates and stack-pointer forms. Dependencies/integration: relies on assembler compression rules, register-class restrictions, and branch-to-label resolution. Risks/study: good breadth, but no explicit `.option arch`; study alongside fail tests to see which constraints are enforced here versus rejected elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcb.s`
Purpose: positive testcase for `Zcb` byte/halfword compressed memory ops and compressed integer transforms. Symbols/config: `target`; compares normal ops (`lbu`, `lh`, `sb`, `zext.b`, `mul`) with compressed forms (`c.lbu`, `c.zext.*`, `c.not`, `c.mul`). Dependencies/integration: depends on Zcb-specific parser/encoder support and alias handling for sign/zero-extension pseudos. Risks/study: useful for opcode presence, but it does not probe illegal register/immediate combinations.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcd.s`
Purpose: positive coverage for `Zcd` compressed double-precision load/store forms. Symbols/config: `target`; comment states scope clearly, then tests `fld`/`fsd` alongside `c.fld`, `c.fldsp`, `c.fsd`, `c.fsdsp`. Dependencies/integration: requires floating-point D support plus compressed-double extension handling. Risks/study: narrow by design; good reference for stack/non-stack encoding split.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcf.s`
Purpose: positive coverage for `Zcf` compressed single-precision load/store forms on RV32. Symbols/config: `target`; comment documents RV32-only intent, then tests `flw`/`fsw` against `c.flw`, `c.flwsp`, `c.fsw`, `c.fswsp`. Dependencies/integration: depends on RV32 arch selection plus F and Zcf support. Risks/study: concise acceptance test; architecture-width gating is the main thing to verify around it.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmop.s`
Purpose: positive mnemonic-acceptance test for compressed MOP instructions. Symbols/config: `target`; enumerates odd-numbered `c.mop.N` forms from 1 to 15. Dependencies/integration: hits opcode-table entries for `Zcmop`. Risks/study: only mnemonic coverage; missing invalid-number cases and operand semantics because these forms are operandless.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-mv.s`
Purpose: positive coverage for `Zcmp` move-family instructions between ABI-saved registers and general regs. Symbols/config: `target`; tests `cm.mva01s` and `cm.mvsa01` with valid-looking and boundary register combinations. Dependencies/integration: depends on register-class validation for compressed move encodings. Risks/study: good for parser acceptance around ABI names versus raw `xN`; compare with push/pop tests for the rest of Zcmp.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-push-pop-fail.s`
Purpose: negative testcase for rejecting invalid `Zcmp` push/pop register lists and stack immediates. Symbols/config: `target`; comments split failures into `reg_list` and `spimm`, covering `cm.push`, `cm.pop`, `cm.popret`, `cm.popretz`. Dependencies/integration: assembler must diagnose illegal callee-save sets and disallowed frame sizes. Risks/study: especially useful for constraint documentation because the bad cases are hand-picked boundary violations.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmp-push-pop.s`
Purpose: comprehensive positive coverage for `Zcmp` prologue/epilogue compressed forms. Symbols/config: `target`; exercises ABI and numeric reg-list syntax, many legal `spimm` values, and all four instruction families (`push`, `pop`, `popret`, `popretz`). Dependencies/integration: validates parsing of register ranges, ABI aliases, and encoded stack adjustments. Risks/study: high combinational coverage but no labels/control flow; strong reference for allowed reg-list/size matrix.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmt-fail.s`
Purpose: negative testcase for `Zcmt` jump-table style compressed ops. Symbols/config: `target`; rejects out-of-range immediates (`-1`, `256`) and wrong operand type (`x0`) for `cm.jt`/`cm.jalt`. Dependencies/integration: tests immediate range checks and operand class validation. Risks/study: tight and clear; paired positive file defines the accepted range.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zcmt.s`
Purpose: positive acceptance test for valid `Zcmt` table jump forms. Symbols/config: `target`; uses low/high in-range immediates for `cm.jt` and `cm.jalt`. Dependencies/integration: depends on compressed-table-jump opcode support and unsigned immediate bounds. Risks/study: only range smoke test; not enough to expose relocation or label forms if those exist.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zdinx.s`
Purpose: positive coverage for `Zdinx`, where FP double operations are encoded with integer register operands. Symbols/config: `target`; includes arithmetic, fused ops, conversions, sign-injection, compares, moves, and classification, often with and without explicit rounding modes. Dependencies/integration: depends on parser accepting integer regs in FP opcode positions and enforcing legal optional rounding syntax. Risks/study: strong opcode breadth; watch especially `fgt`/`fge` aliases and integer-register naming in disassembly.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zext-to-pack.s`
Purpose: focused testcase for `zext.h` handling, likely around aliasing/rewrite to packed instructions in assembler or disassembler flows. Symbols/config: `target` with one `zext.h a0, a0`. Dependencies/integration: depends on pseudo-op expansion or canonicalization logic. Risks/study: single-instruction regression test; meaning comes from associated expected output, not from this source alone.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-32.s`
Purpose: positive coverage for 32-bit-side `Zfa` move-half/pair instructions involving double data. Symbols/config: `target`; tests `fmvh.x.d` and `fmvp.d.x`. Dependencies/integration: depends on `Zfa` and width-specific opcode acceptance. Risks/study: narrow regression file, probably added for a specific opcode enablement.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-64.s`
Purpose: positive coverage for 64-bit-side `Zfa` quad-precision move-half/pair instructions. Symbols/config: `target`; tests `fmvh.x.q` and `fmvp.q.x`. Dependencies/integration: requires `Q` plus `Zfa` support and 64-bit environment. Risks/study: another focused enablement test; useful mainly for width/format gating.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-fail.s`
Purpose: negative coverage for `Zfa` literal and conversion diagnostics. Symbols/config: `target`; bad `fli` literal keywords, missing rounding mode for `fcvtmod.w.d`, reserved rounding modes, and an invalid mode token. Dependencies/integration: exercises literal parser and semantic rounding-mode validation. Risks/study: valuable because comments state the intended error category per block.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfa-zvfh.s`
Purpose: positive testcase for the specific feature intersection “`Zfa` plus (`Zfh` or `Zvfh`)” enabling `fli.h`. Symbols/config: `target`; tests decimal, hex-float, and symbolic `inf`/`nan` half literals. Dependencies/integration: hits extension-combination gating, not just opcode existence. Risks/study: good edge-value sample for literal normalization.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfa.s`
Purpose: broad positive coverage for `Zfa` instructions across literal loads, min/max variants, rounding ops, `fcvtmod`, and quiet compare variants. Symbols/config: `target`; extensive `fli.[sdqh]`, `fminm/fmaxm`, `fround/froundnx`, `fltq/fleq`. Dependencies/integration: depends on float literal recognition, optional rounding-mode parsing, and extension-specific opcode tables. Risks/study: one of the richer semantic files; useful as a compact map of the extension’s visible syntax surface.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfbfmin.s`
Purpose: positive coverage for BF16 minimum conversion extension syntax. Symbols/config: `target`; tests `fcvt.bf16.s` with/without rounding mode and `fcvt.s.bf16`. Dependencies/integration: relies on BF16 opcode support and rounding-mode acceptance only where legal. Risks/study: minimal but enough to distinguish bidirectional conversion support.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfhmin-d-insn-class-fail.s`
Purpose: negative regression for extension-class diagnostics rather than operand parsing. Symbols/config: single `fcvt.d.h fa0, fa1` plus comment explaining that extension failure should happen before operand-class complaints. Dependencies/integration: tests diagnostic precedence in the assembler. Risks/study: important for user-facing error quality, not opcode breadth.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfinx-dis-numeric.s`
Purpose: likely disassembly/regname regression for `Zfinx` using numeric/integer register views. Symbols/config: `target`; single `feq.s a0, a1, a2`. Dependencies/integration: depends on choosing integer-style register names for finx-family instructions in disassembly/assembly round-trip. Risks/study: tiny but targeted.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfinx.s`
Purpose: broad positive coverage for `Zfinx` single-precision integer-register FP syntax. Symbols/config: `target`; arithmetic, fused ops, conversions, sign ops, compares, aliases, and classification. Dependencies/integration: same parser behavior as classic FP ops, but with integer regs instead of FPRs. Risks/study: key file for ensuring the assembler’s operand class switches correctly under `Zfinx`.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zhinx.s`
Purpose: broad positive coverage for `Zhinx` half-precision integer-register FP syntax, including conversions to/from wider FP formats. Symbols/config: `target`; arithmetic, fused ops, integer conversions, `fcvt.{s,d,q}.h`, reverse conversions, comparisons, and aliases. Dependencies/integration: requires half-precision, integer-register FP operand handling, and conversion opcode gating. Risks/study: good extension-crossing sample because it mixes H with S/D/Q conversions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicbom-fail.s`
Purpose: negative coverage for cache-block management operand validation. Symbols/config: `target`; rejects nonzero/odd expressions and bare-register forms for `cbo.clean`, `cbo.flush`, `cbo.inval`. Dependencies/integration: tests memory-operand syntax and alignment/offset restrictions for `Zicbom`. Risks/study: the invalid expressions show the parser must accept expressions before semantic rejection.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicbom.s`
Purpose: positive coverage for `Zicbom` cache-block management instructions with legal address expressions. Symbols/config: `target`; tests parenthesized zero offsets and folded arithmetic expressions. Dependencies/integration: validates expression folding in memory operands, not just raw syntax. Risks/study: complements the fail file well by showing accepted address-expression shapes.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicbop-fail.s`
Purpose: negative testcase for `Zicbop` prefetch immediate bounds. Symbols/config: `target`; `prefetch.i/r/w` use out-of-range positive/negative offsets. Dependencies/integration: assembler must enforce the immediate window for prefetch instructions. Risks/study: compact boundary file; no operand-class noise.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicbop.s`
Purpose: positive coverage for legal `Zicbop` prefetch offsets. Symbols/config: `target`; tests small positive, minimum negative, and large positive in-range immediates. Dependencies/integration: exercises sign/range handling in address operands. Risks/study: useful boundary counterpart to the fail case.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicboz-fail.s`
Purpose: negative coverage for `Zicboz` zero-cache-block addressing rules. Symbols/config: `target`; bare reg, nonzero offsets, and arithmetic expressions that do not fold to zero are rejected. Dependencies/integration: tests syntax plus zero-offset semantic enforcement. Risks/study: highlights that expression folding matters to legality.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicboz.s`
Purpose: positive coverage for `cbo.zero` with legal zero-valued address expressions. Symbols/config: `target`; uses `0(x1)`, `(x30)`, and arithmetic expressions folding to zero. Dependencies/integration: validates folded-expression acceptance in zero-offset-only forms. Risks/study: narrow but useful semantic pair with the fail file.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicfisslp-32.s`
Purpose: positive coverage for `Zicfiss`, compressed variants with `Zcmop`, and `Zicfilp` on RV32. Symbols/config: uses `.option push/pop` and `.option arch, rv32...`; exercises `sspush`, `sspopchk`, `ssrdp`, `ssamoswap.w` with aq/rl/aqrl, compressed `c.sspush/c.sspopchk`, and `lpad`. Dependencies/integration: tests per-block arch switching and multi-extension enablement. Risks/study: strong integration sample because it combines feature gating with opcode families and compressed aliases.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicfisslp-64.s`
Purpose: 64-bit counterpart to the previous file, adding `.d` forms of `ssamoswap`. Symbols/config: `.option arch, rv64...`; includes both `(a0)` and `0(a0)` spellings plus compressed and `lpad` blocks. Dependencies/integration: validates RV64-only opcodes and option-scoped architecture changes. Risks/study: good width-specific regression target; same structural role as the RV32 file.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicond.s`
Purpose: positive smoke test for `Zicond` conditional-zero instructions. Symbols/config: `target`; tests `czero.eqz` and `czero.nez`. Dependencies/integration: depends on operand order and condition mnemonic recognition. Risks/study: tiny acceptance file only; no negative coverage.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zihintntl-base.s`
Purpose: baseline encoding test showing `Zihintntl` hints as plain `add`/`c.add` encodings. Symbols/config: `target`; comments map hint mnemonics to base instructions, and `.option arch, +zca` scopes compressed forms. Dependencies/integration: tests raw instruction encoding without hint aliases. Risks/study: useful to compare with `zihintntl.s`, which uses the aliases directly.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zihintntl.s`
Purpose: positive alias/macrology test for `Zihintntl` and compressed hint forms. Symbols/config: defines `INSN_SEQ` and `INSN_SEQ_C` macros, uses `.option arch, +zcb` to trigger compression and explicit `c.ntl.*` names. Dependencies/integration: checks macro expansion, alias recognition, and auto-compression interplay. Risks/study: comments explain the intended compression path, making this a good study file for hint alias behavior.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zilsd-zclsd-fail.s`
Purpose: negative coverage for `Zilsd/Zclsd` load/store-double legality. Symbols/config: `target`; includes base `ld/sd` and compressed `c.ld/c.sd/c.ldsp/c.sdsp` forms chosen to violate register/offset constraints. Dependencies/integration: tests both extension gating and operand restrictions, especially stack-pointer compressed forms. Risks/study: useful for understanding which registers/immediates are invalid, since the positives are nearby.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zilsd-zclsd.s`
Purpose: positive coverage for `Zilsd/Zclsd` legal doubleword memory operations. Symbols/config: `target`; tests base `ld/sd`, compressed register forms, and stack-pointer forms across low and max-like offsets. Dependencies/integration: validates compressed register classes and offset encoding ranges. Risks/study: boundary choices (`136`, `504`) suggest encoded-range coverage, not just syntax smoke.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zimop.s`
Purpose: positive mnemonic sweep for the `Zimop` MOP families. Symbols/config: `target`; enumerates `mop.r.0..31` and `mop.rr.0..7`. Dependencies/integration: purely opcode-table coverage for indexed mnemonic families. Risks/study: no negative numbering tests or semantic checks beyond parser acceptance.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zknd-32.s`
Purpose: positive RV32 crypto test for `Zknd` AES decryption word instructions. Symbols/config: `target`; uses `aes32dsi` and `aes32dsmi` with round-selector immediate `2`. Dependencies/integration: depends on crypto extension gating and immediate-field validation. Risks/study: minimal but enough to exercise mnemonic presence.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zknd-64.s`
Purpose: positive RV64 crypto test for `Zknd` AES decryption/key-schedule instructions. Symbols/config: `target`; covers `aes64ds`, `aes64dsm`, `aes64im`, `aes64ks1i`, `aes64ks2`. Dependencies/integration: tests 64-bit crypto opcode family and key-schedule immediate parsing. Risks/study: not exhaustive on immediates but decent family coverage.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zkne-32.s`
Purpose: positive RV32 crypto test for `Zkne` AES encryption word instructions. Symbols/config: `target`; `aes32esi` and `aes32esmi`. Dependencies/integration: parser/encoder coverage for the encryption-side 32-bit family. Risks/study: tiny mirror of `zknd-32.s`.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zkne-64.s`
Purpose: positive RV64 crypto test for `Zkne` AES encryption/key-schedule instructions. Symbols/config: `target`; `aes64es`, `aes64esm`, `aes64ks1i`, `aes64ks2`. Dependencies/integration: ensures 64-bit encryption family is enabled. Risks/study: mostly opcode existence coverage.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zknh-32.s`
Purpose: positive RV32 crypto hash test mixing SHA-256 and split SHA-512 helper instructions. Symbols/config: `target`; includes `sha256*` unary ops plus `sha512sig*h/l` and `sha512sum*r` ternary ops. Dependencies/integration: tests width-specific opcode selection for `Zknh`. Risks/study: useful because RV32 and RV64 SHA-512 syntax differ.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zknh-64.s`
Purpose: positive RV64 crypto hash test for direct SHA-256 and SHA-512 unary instructions. Symbols/config: `target`; includes `sha256*` and `sha512*` forms. Dependencies/integration: complementary to the RV32 split-op variant. Risks/study: straightforward enablement file.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zksed.s`
Purpose: positive coverage for SM4 scalar instructions under `Zksed`. Symbols/config: `target`; `sm4ed` and `sm4ks` with round immediate. Dependencies/integration: crypto-extension opcode acceptance and immediate-field parsing. Risks/study: narrow family smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zksh.s`
Purpose: positive coverage for SM3 scalar hash permutation instructions under `Zksh`. Symbols/config: `target`; `sm3p0` and `sm3p1`. Dependencies/integration: minimal parser/encoder enablement test. Risks/study: only mnemonic presence.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zqinx.s`
Purpose: broad positive coverage for `Zqinx`, quad-precision integer-register FP syntax. Symbols/config: `target`; arithmetic, fused ops, integer conversions, cross-format conversions, sign ops, compares, and aliases. Dependencies/integration: requires Q-format support plus integer-register FP operand handling. Risks/study: good parity check against `zfinx`/`zdinx`/`zhinx`; especially useful for operand-class consistency across precisions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvbb.s`
Purpose: positive vector-bitmanip coverage for `Zvbb`. Symbols/config: no label needed; tests masked/unmasked `vandn`, bit-reverse, byte-reverse, clz/ctz/cpop, rotates, and widening shift-left with vv/vx/vi forms. Dependencies/integration: depends on vector syntax, mask operand parsing, and immediate range acceptance. Risks/study: good breadth; duplicated `vrev8` lines suggest intentional stability checking rather than extra semantics.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvbc.s`
Purpose: positive vector carry-less multiply coverage for `Zvbc`. Symbols/config: masked/unmasked `vclmul`/`vclmulh` in vv/vx forms. Dependencies/integration: vector operand-class and mask parsing. Risks/study: concise family smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvfbfmin.s`
Purpose: positive coverage for vector BF16 narrowing/widening conversion instructions. Symbols/config: `target`; `vfncvtbf16.f.f.w` and `vfwcvtbf16.f.f.v`, both masked and unmasked. Dependencies/integration: depends on vector BF16 extension enablement and mask syntax. Risks/study: small but checks both conversion directions.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvfbfwma.s`
Purpose: positive coverage for vector BF16 widening multiply-accumulate forms. Symbols/config: `target`; `vfwmaccbf16.vf` and `.vv`, masked/unmasked. Dependencies/integration: tests scalar-FP plus vector operand combinations. Risks/study: narrow opcode-family coverage only.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkb.s`
Purpose: positive vector crypto-bitmanip coverage for `Zvkb`. Symbols/config: subset of vector bit operations: `vandn`, `vbrev8`, `vrev8`, rotates, immediate rotates. Dependencies/integration: overlaps `Zvbb` but likely scoped to the crypto subset. Risks/study: useful for extension-subset gating rather than new syntax.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkg.s`
Purpose: positive vector GCM/GHASH coverage. Symbols/config: `vghsh.vv` and `vgmul.vv`. Dependencies/integration: tests crypto-vector opcode enablement with unusual arities. Risks/study: minimal surface, likely regression-oriented.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkn.s`
Purpose: positive umbrella test for vector NIST crypto subset composition. Symbols/config: mixes `vaesdf`, `vsha2ch`, and shared bitmanip ops (`vandn`, rotates, reverses). Dependencies/integration: verifies aggregated extension enables all constituent opcodes. Risks/study: important for feature composition, not just individual opcodes.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvknc.s`
Purpose: positive coverage for vector NIST crypto plus carry-less multiply subset. Symbols/config: `vaesdf`, `vsha2ch`, `vclmul`, `vclmulh` masked/unmasked. Dependencies/integration: extension-composition test. Risks/study: shows which subfamily mix the assembler should accept under `Zvknc`.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkned.s`
Purpose: positive vector AES-specific coverage for `Zvkned`. Symbols/config: includes `.vv` and `.vs` round ops, key schedule immediates, and `vaesz`. Dependencies/integration: tests both vector-vector and vector-scalar AES encodings plus immediate constraints. Risks/study: broad family sampler; immediate values `2` and `14` likely chosen as valid boundaries.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkng.s`
Purpose: positive umbrella coverage for vector NIST crypto plus GHASH subset. Symbols/config: `vaesdf`, `vsha2ch`, `vghsh`, `vgmul`. Dependencies/integration: extension-composition acceptance. Risks/study: compact but useful for dependency gating.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvknha_zvknhb.s`
Purpose: positive coverage for vector SHA-2 helper subsets `Zvknha`/`Zvknhb`. Symbols/config: `vsha2ch`, `vsha2cl`, `vsha2ms`. Dependencies/integration: validates opcode presence across the SHA helper subsets. Risks/study: family smoke test only.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvks.s`
Purpose: positive umbrella coverage for vector ShangMi crypto subset composition. Symbols/config: mixes `vsm4k`, `vsm3c`, and bitmanip ops from the shared subset. Dependencies/integration: verifies composed extension enables both ShangMi and helper bitmanip ops. Risks/study: analogous to `zvkn.s`, but for SM-family crypto.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvksc.s`
Purpose: positive umbrella coverage for vector ShangMi plus carry-less multiply subset. Symbols/config: `vsm4k`, `vsm3c`, `vclmul`, `vclmulh`. Dependencies/integration: extension composition acceptance. Risks/study: compact but clear.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvksed.s`
Purpose: positive vector SM4 coverage. Symbols/config: `vsm4k.vi` at low/high immediates and `vsm4r` in `.vv`/`.vs` forms. Dependencies/integration: tests immediate range and operand-shape diversity within the SM4 family. Risks/study: stronger than a pure smoke test because of boundary-like immediates.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvksg.s`
Purpose: positive umbrella coverage for vector ShangMi plus GHASH subset. Symbols/config: `vsm4k`, `vsm3c`, `vghsh`, `vgmul`. Dependencies/integration: extension-composition gating. Risks/study: short composition check.

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvksh.s`
Purpose: positive vector SM3 coverage. Symbols/config: `vsm3c.vi` with low/high immediates and `vsm3me.vv`. Dependencies/integration: tests immediate-bound acceptance and message-expansion opcode enablement. Risks/study: focused and useful for immediate encoding edges.

## `sources/binutils-gdb/gas/testsuite/gas/rl78/pr19157.s`
Purpose: RL78 regression for stack-pointer-relative memory syntax, likely from PR19157. Symbols/config: `.text` and `.end`; uses `[sp]`, `[sp + 0]`, `[sp + 1/2]` across byte/word loads and stores. Dependencies/integration: tests parser equivalence of omitted versus explicit zero displacement. Risks/study: narrow syntax regression rather than encoding breadth.

## `sources/binutils-gdb/gas/testsuite/gas/rl78/pr19158.s`
Purpose: RL78 regression for SFR/SFRP absolute-address handling and `xch` legality, likely from PR19158. Symbols/config: `.set sfr/sfrp` aliases to `0xffff8`; exercises `mov`, `movw`, immediates, and exchanges against high-memory addresses. Dependencies/integration: tests special-function-register address classification and alias resolution. Risks/study: strong for weird address-space parsing, not general instruction coverage.

## `sources/binutils-gdb/gas/testsuite/gas/rl78/pr19159.s`
Purpose: RL78 regression for `[de]` and `[de + disp]` addressing forms, likely from PR19159. Symbols/config: `.text`/`.end`; byte loads/stores and `movw` from `de` indirect with explicit `+0`/`+1`. Dependencies/integration: parser normalization of register-indirect displacement syntax. Risks/study: very syntax-focused.

## `sources/binutils-gdb/gas/testsuite/gas/rl78/sp-relative-movw.s`
Purpose: RL78 coverage for `movw` involving `sp` and absolute words. Symbols/config: no labels; tests `movw sp,#imm`, transfers between `sp` and `ax/hl/bc/de`, and absolute `!0xffff8`. Dependencies/integration: ensures `sp` is accepted as both source and destination where legal. Risks/study: good operand-class regression file.

## `sources/binutils-gdb/gas/testsuite/gas/rx/macros.inc`
Purpose: shared macro/include file defining operand-domain generators for RX assembler tests. Symbols/config: many `macro` definitions for register classes, immediates, displacements, conditions, and label ranges, ending with `.text`. Dependencies/integration: feeds other RX tests that use macro-driven combinatorics. Risks/study: central scaffolding; mistakes here would fan out widely across tests.

## `sources/binutils-gdb/gas/testsuite/gas/rx/pr19665.s`
Purpose: RX regression for immediate-to-memory `mov.[bwl]` with register-indirect destinations over several registers. Symbols/config: three blocks for `.b/.w/.l`, covering `[r0]`, `[r1]`, `[r2]`, `[r13..r15]`. Dependencies/integration: tests encoding/acceptance of indirect register destinations across register-number ranges. Risks/study: narrow but good for register-class regressions.

## `sources/binutils-gdb/gas/testsuite/gas/rx/pr22737.s`
Purpose: RX regression around raw byte emission from escape-heavy `.ascii`. Symbols/config: single `.ascii` literal containing octal escapes and punctuation. Dependencies/integration: likely tied to object emission or string parsing rather than instruction encoding. Risks/study: source is opaque without expected bytes, but clearly targets lexer/assembler string handling.

## `sources/binutils-gdb/gas/testsuite/gas/rx/rx-asm-bad.s`
Purpose: negative-ish/directive coverage file for RX-specific pseudo-ops and assembler control features. Symbols/config: many RX directives (`.ID`, `.INITSCT`, `.CALL`, `.FB`, `.SB`, `.RVECTOR`, `.BTEQU`, `.INSTR`, `.ASSERT`, `.LIST`, `.PAGE`, `.VER`, `.END`) plus one trailing line intended to be emitted/not assembled after `.END`. Dependencies/integration: stresses directive parser, symbol-definition syntax, and end-of-assembly behavior. Risks/study: high semantic density; comments are sparse, so expected diagnostics/output matter a lot.

## `sources/binutils-gdb/gas/testsuite/gas/rx/rx-asm-good.inc`
Purpose: commented include file demonstrating RX macro syntax without actually expanding code. Symbols/config: commented-out `.MACRO`, `.IF`, `.LOCAL`, token pasting with `@`, and `.ENDM`. Dependencies/integration: included by the “good” file to exercise `.INCLUDE` resolution without affecting output. Risks/study: because content is commented, its main role is include-path and file-structure coverage.

## `sources/binutils-gdb/gas/testsuite/gas/rx/rx-asm-good.s`
Purpose: positive directive-rich RX assembler file. Symbols/config: `.INCLUDE ..FILE@.inc`, section/origin/globals, `.MREPEAT`, `.STK`, conditional assembly, anonymous labels `?`, many data pseudo-ops (`.ADDR`, `.BLK*`, `.BYTE`, `.DOUBLE`, `.FIXED`, `.FLOAT`, `.LWORD`, `.WORD`). Dependencies/integration: integrates include handling, expression evaluation, control directives, sections, and data emission. Risks/study: one of the more important RX directive tests; broad but not obviously architecture-instruction focused.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/abs.s`
Purpose: positive HCS12Z arithmetic-unary coverage for `abs` across data registers. Symbols/config: bare instruction list over `d0..d7`. Dependencies/integration: opcode-table acceptance for every D register. Risks/study: simple register-class sweep.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/adc-imm.s`
Purpose: positive immediate-form coverage for `adc` across differently sized D registers. Symbols/config: tests 8-, 16-, and larger immediates on `d0..d7`. Dependencies/integration: validates operand-size inference per destination register class. Risks/study: useful for width-selection behavior and sign/zero handling of immediates.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/adc-opr.s`
Purpose: positive non-immediate `adc` operand-mode sweep. Symbols/config: mixes indexed, stack-relative, pre/post inc/dec, register, direct, indirect, and register-offset forms. Dependencies/integration: exercises the rich S12Z addressing parser. Risks/study: valuable operand-mode sampler; good template for reading other S12Z ALU files.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/add-imm.s`
Purpose: positive immediate-form `add` coverage mirroring `adc-imm.s`. Symbols/config: labeled `start`; same spread across `d0..d7`. Dependencies/integration: immediate encoding by destination width. Risks/study: regression-friendly because values span byte/word/24-bit cases.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/add-opr.s`
Purpose: positive operand-form `add` sweep. Symbols/config: varied addressing modes and register/direct forms. Dependencies/integration: S12Z addressing-mode parser and opcode selector. Risks/study: useful side-by-side with `sub-opr.s`/`and-opr.s` to spot mode consistency.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/and-imm.s`
Purpose: positive immediate-form `and` coverage, including large signed/unsigned constants. Symbols/config: labeled `start`; uses byte/word/32-bit-like immediates. Dependencies/integration: immediate parser and width-specific encoding. Risks/study: large negative constant on `d7` is a good sign-extension edge.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/and-opr.s`
Purpose: positive operand-form `and` sweep across direct, indexed, indirect, and register modes. Symbols/config: rich addressing mix including `[123456]` and `(d0,s)`. Dependencies/integration: parser coverage for expression/addressing combinations. Risks/study: concise but representative.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/and-or-cc.s`
Purpose: coverage for condition-code logical immediates. Symbols/config: label `xx`; `andcc` and `orcc` with immediates. Dependencies/integration: special CC-register instruction parsing. Risks/study: very small file, likely regression-specific.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bfext-special.s`
Purpose: focused regression for one special `bfext.w` operand combination. Symbols/config: single memory-source, register-dest, bit-range-immediate form. Dependencies/integration: tests bitfield syntax `#13:3` with indexed memory source. Risks/study: likely added for a previously broken parse/encode corner.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bfext.s`
Purpose: broad positive coverage for S12Z bitfield extract/insert syntax and addressing variations. Symbols/config: both `bfext` and `bfins` with size suffixes `.b/.w/.p/.l`, register/memory permutations, and bit-range immediates. Dependencies/integration: complex operand parser combining address modes, width suffixes, and bit-range syntax. Risks/study: high-value reference for S12Z bitfield grammar.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bit-manip-invalid.s`
Purpose: invalid/opaque bit-manipulation regression, noted as more disassembler-focused than assembler-focused. Symbols/config: raw `DC.L/DC.B/DC.W` data around `nop`s. Dependencies/integration: likely feeds objdump/disassembler tests with illegal encodings. Risks/study: source itself carries little semantics beyond “emit exact bytes”.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bit-manip.s`
Purpose: positive bit-manipulation coverage for register and memory targets. Symbols/config: `bclr`, `bset`, `btgl` in register/immediate and memory/immediate or memory/register forms, with size suffixes. Dependencies/integration: exercises bit index parsing, suffix-based width selection, and addressing modes. Risks/study: good overview of the family.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bit.s`
Purpose: positive `bit` instruction coverage over immediate, direct, register, and many addressing modes. Symbols/config: mixes signed/unsigned immediates and memory forms like `(-s)`, `[15256]`, `(d5,x)`. Dependencies/integration: parser and encoder for a large operand matrix. Risks/study: good boundary sampler for immediates and addressing.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bra-expression-defined.s`
Purpose: branch-expression regression where target label exists and addends are applied. Symbols/config: `loop` label; `bra`, `brclr.b`, and `tbne` jump to `loop+offset`. Dependencies/integration: tests relocatable expression handling in branch operands. Risks/study: useful contrast with the undefined-label variant.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bra-expression-undef.s`
Purpose: same branch-expression pattern as above, but with undefined `loop`, likely to check relocation/error behavior. Symbols/config: no `loop` definition. Dependencies/integration: unresolved-symbol handling with added constants on branch-like operands. Risks/study: diagnostic/relocation precedence test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/bra.s`
Purpose: positive conditional/unconditional branch family sweep. Symbols/config: labels `L1..L4`; all classic condition mnemonics plus `*+2` and `*-4` PC-relative syntax. Dependencies/integration: branch opcode table, label resolution, and current-location expressions. Risks/study: good mnemonic inventory file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/brclr-symbols.s`
Purpose: branch-on-bit regression using symbol targets. Symbols/config: label `foo`; tests `brclr/brset` with register and memory operands targeting that label. Dependencies/integration: symbol resolution combined with bit-branch operand parsing. Risks/study: small but useful symbol/addressing integration check.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/brset-clr-opr-imm-rel.s`
Purpose: positive coverage for memory-operand bit branch with immediate bit numbers and relative targets. Symbols/config: `brset`/`brclr` with `.b/.w/.l`, varied addressing, and `*+N` targets. Dependencies/integration: branch-distance encoding and bit-index validation by width. Risks/study: good displacement-range sampler.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/brset-clr-opr-reg-rel.s`
Purpose: positive coverage for memory-operand bit branch using register bit selectors. Symbols/config: label `L1`; mixes `brclr/brset` with memory forms and local-relative targets. Dependencies/integration: register-bit operand parsing plus branch resolution. Risks/study: complements the immediate-bit variant.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/brset-clr-reg-imm-rel.s`
Purpose: positive coverage for register-target bit branches with immediate bit numbers. Symbols/config: labels `L1/L2`; several forward/backward `*±N` targets and larger negative offsets. Dependencies/integration: validates branch-distance handling together with bit-index ranges. Risks/study: useful for short vs long relative encodings.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/brset-clr-reg-reg-rel.s`
Purpose: positive coverage for register/register bit-branch forms. Symbols/config: `brset`/`brclr` with two D regs and mixed positive/negative branch offsets. Dependencies/integration: parser support for register bit selectors on register operands. Risks/study: narrow family case.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/clb.s`
Purpose: positive coverage for `clb` register-register combinations. Symbols/config: all pairings across `d0..d7` in mirrored order. Dependencies/integration: opcode acceptance over full D-register set. Risks/study: pure register-sweep smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/clr-opr.s`
Purpose: positive memory-operand coverage for `clr` with size suffixes. Symbols/config: uses `(s+)`, `(45,x)`, absolute direct, and indirect indexed forms. Dependencies/integration: suffix-driven width plus addressing-mode parsing. Risks/study: compact coverage file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/clr.s`
Purpose: positive register-form `clr` coverage for D regs and index regs `x/y`. Symbols/config: label `L1`; clears `d0..d7`, `x`, and `y`. Dependencies/integration: tests operand-class acceptance across scalar register types. Risks/study: small but useful.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-imm.s`
Purpose: positive immediate `cmp` coverage for D regs and index regs. Symbols/config: label `here`; byte/word/24-bit immediates on D regs, larger signed immediates on `x`/`y`. Dependencies/integration: width-sensitive immediate encoding. Risks/study: good register-width map.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-opr-inc.s`
Purpose: positive `cmp` coverage over pre/post increment and decrement addressing. Symbols/config: comments note X/Y/S patterns; includes register-to-memory and x/y comparisons. Dependencies/integration: tests special auto-update address forms. Risks/study: useful to isolate increment/decrement grammar.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-opr-rdirect.s`
Purpose: positive `cmp` coverage for direct register-offset addressing `(dN,base)`. Symbols/config: comments explain mode; uses stack/x/y bases. Dependencies/integration: tests register-displacement syntax. Risks/study: narrow addressing-mode regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-opr-reg.s`
Purpose: positive register-register `cmp` sweep. Symbols/config: compares each `dN` to itself. Dependencies/integration: basic register operand acceptance. Risks/study: mainly a smoke file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-opr-rindirect.s`
Purpose: positive `cmp` coverage for indirect register-offset addressing `[dN,base]`. Symbols/config: comments note mode; various D regs and x/y bases. Dependencies/integration: parser distinction between direct and indirect register-offset forms. Risks/study: complementary to `cmp-opr-rdirect.s`.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-opr-sxe4.s`
Purpose: positive short-immediate `cmp` coverage for small signed values. Symbols/config: comment notes short form; immediates cluster around encodable small range. Dependencies/integration: likely tests compact encoding selection. Risks/study: good boundary file for short-immediate optimizer/encoder.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-opr-xys.s`
Purpose: positive `cmp` coverage for constant-offset stack/index addressing. Symbols/config: comment notes x/y/s mode; small offsets against various D regs. Dependencies/integration: displacement parsing for fixed offsets. Risks/study: simple addressing sweep.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-s-imm.s`
Purpose: positive immediate comparisons against stack pointer `s`. Symbols/config: range spans 0, ±1, byte, word, and large 19-bit-like values. Dependencies/integration: special handling for `s` as destination/source register class. Risks/study: good immediate-range boundary sampler.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-s-opr.s`
Purpose: positive operand-form comparisons involving `s`. Symbols/config: uses stack/index/direct/indirect/direct-absolute and `(1233,d2)`. Dependencies/integration: parser support for stack pointer as arithmetic operand plus broad addressing modes. Risks/study: rich but compact.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/cmp-xy.s`
Purpose: single regression for `cmp x, y`. Symbols/config: one instruction. Dependencies/integration: tests index-register compare form. Risks/study: tiny targeted acceptance test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/com-opr.s`
Purpose: positive memory-operand complement coverage. Symbols/config: `com.b/.w/.l` on indirect/indexed forms. Dependencies/integration: width suffix plus addressing parser. Risks/study: straightforward.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/complex-shifts.s`
Purpose: positive coverage for three-operand “complex” shift forms mixing register, source operand, and destination operand. Symbols/config: `lsl/lsr/asl/asr` with varied size suffixes and mixed address modes. Dependencies/integration: complex operand ordering and width suffix handling. Risks/study: good stress test for grammar ambiguity.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/db-tb-cc-opr.s`
Purpose: positive coverage for `db*`/`tb*` condition-code forms on memory operands. Symbols/config: several suffixes and address modes with relative targets. Dependencies/integration: combined condition mnemonic, width suffix, memory operand, and branch displacement parsing. Risks/study: broad family sampler.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/db-tb-cc-reg.s`
Purpose: positive coverage for `db*`/`tb*` condition-code forms on registers and x/y. Symbols/config: many forward/backward offsets and repeated conditions. Dependencies/integration: branch range handling on register-based decrement/test branch instructions. Risks/study: useful displacement/reg-class stress file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/dbCC.s`
Purpose: positive regression for `dbne` on D regs, `x`, `y`, and memory byte form targeting a symbol. Symbols/config: label `foo`. Dependencies/integration: operand-class handling for the `dbCC` family. Risks/study: compact coverage of the family’s allowed first operands.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/dec-opr.s`
Purpose: positive memory-operand decrement coverage. Symbols/config: `.b/.w/.l` with indirect/direct addressing. Dependencies/integration: suffix and addressing parser. Risks/study: simple smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/dec.s`
Purpose: positive register decrement sweep. Symbols/config: label `L1`; decrements all `d0..d7`. Dependencies/integration: opcode acceptance per D reg. Risks/study: basic.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/div.s`
Purpose: positive coverage for signed/unsigned divide family with various size suffixes and operand kinds. Symbols/config: `divs/divu` with immediate, register, memory, and `.lp` forms. Dependencies/integration: width suffix, three-operand parsing, and special long-pair variants. Risks/study: good opcode-family reference.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/dollar-hex.s`
Purpose: regression for `$`-prefixed hexadecimal constants and parsing around negative indexed syntax. Symbols/config: comments explicitly note ambiguity avoidance with `(-$23, s)`. Dependencies/integration: lexer/parser treatment of `$` hex literals in operands. Risks/study: syntax-focused and valuable.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/eor.s`
Purpose: positive `eor` coverage over immediates and varied addressing modes. Symbols/config: same shape as `bit.s`/`or-opr.s`. Dependencies/integration: operator-family consistency across addressing parser. Risks/study: representative ALU test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/exg.s`
Purpose: positive exchange/sign-extend register-form coverage. Symbols/config: `exg` across D regs, `x/y`, condition-code pieces (`cch/ccl/ccw`), plus `sex`. Dependencies/integration: tests legal cross-class register transfers. Risks/study: good operand-class stress file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ext24-ld-xy.s`
Purpose: raw-encoding regression for 24-bit extended `LD X/Y` forms. Symbols/config: `.long` literals annotated with intended decoded mnemonics. Dependencies/integration: more disassembler/encoding verification than parser coverage. Risks/study: source intentionally bypasses mnemonic parsing.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/imm-dest.s`
Purpose: negative testcase for illegal immediate destinations or immediate targets to unary ops. Symbols/config: comment states all should error; examples include `st d0,#2`, `mov.b d0,#4`, `inc.b #1`. Dependencies/integration: operand-role validation. Risks/study: clear diagnostic target file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/inc-opr.s`
Purpose: positive memory-operand increment coverage. Symbols/config: `.b/.w/.l` with indexed and absolute forms. Dependencies/integration: addressing-mode plus suffix parsing. Risks/study: very small.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/inc.s`
Purpose: positive register increment sweep. Symbols/config: label `L1`; increments all D regs. Dependencies/integration: basic opcode acceptance. Risks/study: smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/inh.s`
Purpose: positive inherent-instruction coverage. Symbols/config: `swi`, `rts`, `bgnd`, `nop`. Dependencies/integration: opcode-table basics for no-operand instructions. Risks/study: tiny inventory file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/jmp.s`
Purpose: positive jump coverage across register, indexed, auto-inc/dec, indirect, and absolute forms. Symbols/config: many address expressions and absolute values. Dependencies/integration: broad addressing parser for control-flow ops. Risks/study: strong grammar coverage.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/jsr.s`
Purpose: positive subroutine-call coverage across the same operand landscape as `jmp.s`. Symbols/config: includes `(0,x)` edge case. Dependencies/integration: call-form operand parsing. Risks/study: complements `jmp.s`; useful for any differences in allowable forms.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/labels.s`
Purpose: label-versus-register-name parsing regression. Symbols/config: comments show `c` and `xavier` are labels while `d1` is a register used as an address. Dependencies/integration: lexer symbol classification. Risks/study: tiny but critical for ambiguity handling.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-imm-page2.s`
Purpose: positive immediate `ld s,#imm` coverage, likely for page-2 encodings. Symbols/config: two stack-pointer immediate loads, one negative, one positive. Dependencies/integration: special handling for `s` and alternate opcode page selection. Risks/study: narrow regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-imm.s`
Purpose: broad positive immediate-load coverage. Symbols/config: label `here`; loads D regs, `x`, `y`, and comments note special encodings for 16-bit-looking constants on `x/y`. Dependencies/integration: width-sensitive immediate encoding and possible short-form selection. Risks/study: good baseline for immediate load semantics.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-immu18.s`
Purpose: raw-byte/encoding regression for unsigned-18-bit immediate load forms. Symbols/config: emitted `.long` values followed by `nop`. Dependencies/integration: likely validated via disassembly against intended special encodings. Risks/study: mnemonic meaning is external to the source comments.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-large-direct.s`
Purpose: positive direct-address load coverage for large absolute addresses. Symbols/config: loads D regs and `x/y` from addresses around `0x800000`. Dependencies/integration: direct-address width/encoding selection. Risks/study: boundary-oriented absolute-address regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-opr.s`
Purpose: positive non-immediate `ld` coverage over register-offset, indexed, indirect, register, and mixed register-class loads. Symbols/config: includes loads into `x` and `y`. Dependencies/integration: broad addressing and operand-class handling. Risks/study: central file for generic load grammar.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-s-opr.s`
Purpose: positive operand-form loads into stack pointer `s`. Symbols/config: uses indirect/direct memory and `(-s)`. Dependencies/integration: special-case operand class for `s`. Risks/study: targeted regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-small-direct.s`
Purpose: positive direct-address loads using local labels and small numeric addresses. Symbols/config: labels `L1/L3/.L2`; mixes symbol references and small immediates for `x/y`. Dependencies/integration: symbol resolution into direct-address encoding. Risks/study: good small-direct counterpart to `ld-large-direct.s`.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/lea-immu18.s`
Purpose: raw-encoding regression for `lea`-related unsigned-18-bit immediates. Symbols/config: three `.short` values only. Dependencies/integration: disassembly/encoding validation rather than parser coverage. Risks/study: intentionally opaque without expected-output context.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/lea.s`
Purpose: positive `lea` coverage on `s`, `d6/d7`, `x`, and `y`. Symbols/config: varied positive/negative offsets and bases. Dependencies/integration: address-expression parsing with destination-class variation. Risks/study: compact but representative.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mac.s`
Purpose: positive multiply-accumulate family coverage (`macs/macu`). Symbols/config: immediate, register, memory, and `.lp` forms across size suffixes. Dependencies/integration: three-operand parser and long-pair variants. Risks/study: family sampler.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/min-max.s`
Purpose: broad positive coverage for signed/unsigned min/max instructions across many addressing modes. Symbols/config: `maxs/mins/maxu/minu` with direct, indirect, pre/post inc/dec, register-offset, and p/s/x/y bases. Dependencies/integration: strong address-mode parser exercise. Risks/study: good stress file for unusual operand combinations.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mod.s`
Purpose: positive modulus family coverage (`mods/modu`). Symbols/config: same shape as divide/multiply family files. Dependencies/integration: parser for three-operand arithmetic and `.lp` variant. Risks/study: opcode-family regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mov-imm-reloc.s`
Purpose: relocation-focused regression for immediate-to-memory `mov` with external symbol addends. Symbols/config: `.extern xxx`; `mov.p/w/l #xxx+N,(0,s)`. Dependencies/integration: relocation generation for different operand widths. Risks/study: important ABI/object-format test more than parser test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mov.s`
Purpose: positive `mov` family coverage for immediate-to-memory and memory-to-memory forms across widths. Symbols/config: `.b/.w/.p/.l`, mixed addressing, and source/dest memory operands. Dependencies/integration: complex move grammar and width-specific encodings. Risks/study: useful reference because memory-to-memory syntax can be uncommon.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mul-imm.s`
Purpose: positive signed/unsigned multiply-immediate coverage. Symbols/config: `muls/mulu` with `.b/.w/.l` and progressively larger constants. Dependencies/integration: width selection and immediate parsing. Risks/study: narrow family test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mul-opr-opr.s`
Purpose: positive multiply coverage where both source operands are memory-like/address operands. Symbols/config: `muls.bb`, `mulu.bw`, etc., across mixed source-width pairings. Dependencies/integration: complex suffix grammar and dual-memory operand parsing. Risks/study: unusual and valuable edge coverage.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mul-opr.s`
Purpose: positive mixed register/immediate/memory multiply coverage. Symbols/config: `muls/mulu` with `.b/.w/.l` and varied addressing. Dependencies/integration: operand-shape parser. Risks/study: complements immediate-only and register-only variants.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mul-reg.s`
Purpose: positive register-register-register multiply sweep for signed and unsigned forms. Symbols/config: dense permutations through `d0..d7`. Dependencies/integration: basic register-class coverage. Risks/study: smoke inventory.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mul.s`
Purpose: smaller mixed multiply family sample, likely legacy/basic coverage. Symbols/config: subset of `qmulu`-style source shapes. Dependencies/integration: arithmetic family opcode acceptance. Risks/study: overlaps neighboring multiply tests.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/neg-opr.s`
Purpose: broad positive coverage for unary `neg` on memory, register, and many addressing forms. Symbols/config: `.b/.w/.l` with direct, indexed, indirect, pre/post inc/dec, and register-offset modes. Dependencies/integration: unary-op addressing grammar. Risks/study: strong operand-mode sampler.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/not-so-simple-shifts.s`
Purpose: positive coverage for memory-based shifts with immediate counts. Symbols/config: `lsl/lsr/asl/asr` using memory source/destination combos and explicit counts. Dependencies/integration: multi-operand shift grammar. Risks/study: complements `complex-shifts.s`.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-18u.s`
Purpose: regression for 18-bit unsigned operand addressing limits with register offsets. Symbols/config: repeated `sub d7,(disp,Dn)` near the `262143/262144/262145` boundary. Dependencies/integration: expression range classification for this addressing mode. Risks/study: clearly boundary-driven.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-expr.s`
Purpose: regression for expressions in operand positions. Symbols/config: `equiv FOO, 0x1230`; `clr.b FOO+9`. Dependencies/integration: symbol-plus-addend evaluation inside memory operands. Risks/study: very focused parser/expression test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-ext-18.s`
Purpose: positive coverage for 18-bit extended OPR addressing. Symbols/config: comments say it should encode to four bytes; two `sub` instructions at `0x2abcd`/`0x1feed`. Dependencies/integration: address-range-based encoding selection. Risks/study: size/encoding regression rather than syntax breadth.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-idx-24-reg.s`
Purpose: targeted regression for 24-bit indexed register-offset addressing. Symbols/config: single `clr.b (175053,d2)`. Dependencies/integration: parser and encoder for large displacement plus D-reg base. Risks/study: very narrow boundary case.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-idx3-reg.s`
Purpose: positive coverage for 24-bit index/direct forms with raw constants. Symbols/config: label `L1`; `ld y,[0x112233,x]`, `neg.l [0x117766]`, `mov.b #-102,0x11bbcc`. Dependencies/integration: large-address parsing across different instruction families. Risks/study: compact multi-op regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-idx3-xysp-24.s`
Purpose: regression for large signed displacements off `x` and `y`. Symbols/config: two `ld` instructions with negative and positive large offsets. Dependencies/integration: sign/range handling for 24-bit indexed displacements. Risks/study: boundary-focused.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-indirect-expr.s`
Purpose: regression for indirect expression operands. Symbols/config: `ld d7,[FOO+1]`; `FOO` must come externally from harness or paired setup. Dependencies/integration: expression evaluation inside indirect brackets. Risks/study: tiny and context-dependent.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-symbol.s`
Purpose: broad symbol-operand regression across much of the S12Z instruction set. Symbols/config: defines `sym1/sym2`, then uses them in moves, ALU ops, inc/dec/clr/com/neg, loads/stores, jumps/calls, bit branches, multiply/divide families, bitfield ops, and more. Dependencies/integration: symbol resolution, relocation typing, and operand-kind dispatch across many mnemonics. Risks/study: one of the most important S12Z integration files because it touches many relocation-sensitive paths.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/or-imm.s`
Purpose: positive immediate `or` coverage across D regs and varied constant widths/signs. Symbols/config: labeled `start`; includes negative and 32-bit-like values. Dependencies/integration: immediate width/encoding selection. Risks/study: standard ALU immediate sampler.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/or-opr.s`
Purpose: positive operand-form `or` coverage. Symbols/config: mixes indexed, direct, register, and indirect forms. Dependencies/integration: address-mode parser consistency. Risks/study: complements `and-opr.s`/`eor.s`.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/p2-mul.s`
Purpose: positive page-2 arithmetic-family shorthand coverage. Symbols/config: `qmuls`, `qmulu`, `divs`, `divu`, `mods`, `modu` without size suffixes. Dependencies/integration: alternate opcode-page selection and unsuffixed mnemonic acceptance. Risks/study: concise regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/page2-inh.s`
Purpose: positive inherent-instruction coverage for page-2/system-style ops. Symbols/config: `RTI`, `SYS`, `STOP`, `WAI`. Dependencies/integration: case-insensitive mnemonic parsing and page-2 opcode recognition. Risks/study: tiny inventory.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/pc-rel-bad.s`
Purpose: negative branch-range regression. Symbols/config: comments explain both `bne` should fail due to out-of-range destinations, with `.fill` controlling exact distances. Dependencies/integration: branch displacement calculation and range diagnostics. Risks/study: precise boundary engineering makes it a useful regression anchor.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/pc-rel-good.s`
Purpose: positive counterpart to `pc-rel-bad.s`, verifying just-in-range branch distances. Symbols/config: `.fill` values place targets at accepted limits. Dependencies/integration: exact PC-relative range calculation. Risks/study: good boundary comparison file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/psh-pul.s`
Purpose: positive push/pull coverage for register groups and named bundles. Symbols/config: labels `here/there`; tests `all`, `all16b`, mixed CC/D regs, and `x,y`. Dependencies/integration: parser support for grouped register-list syntax. Risks/study: useful for calling-convention-related encodings.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/qmul.s`
Purpose: positive saturating/quad multiply family coverage (`qmuls/qmulu`). Symbols/config: same structural matrix as `mul.s`. Dependencies/integration: size suffix, operand parsing, and special `.lp` variant. Risks/study: family smoke coverage.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/reg-prefix.s`
Purpose: regression for `--mreg-prefix=%`, ensuring prefixed registers remain distinguishable from symbols. Symbols/config: comment states intent; label named `d0`; uses `%d1`, `%d0`, and symbol `d0`. Dependencies/integration: lexer configuration and symbol/register disambiguation. Risks/study: important CLI-mode regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/rotate.s`
Purpose: positive rotate family coverage for register and memory operands. Symbols/config: `ror`/`rol` with `.b/.w/.p/.l` and varied addressing. Dependencies/integration: unary rotate grammar. Risks/study: representative operator-family file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/sat.s`
Purpose: positive `sat` register sweep. Symbols/config: `sat d0..d7`. Dependencies/integration: opcode acceptance across D regs. Risks/study: smoke test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/sbc-imm.s`
Purpose: positive immediate `sbc` coverage with mixed signed/unsigned constants. Symbols/config: spans byte, word, and larger constants. Dependencies/integration: immediate parsing and width selection. Risks/study: similar role to `sub-imm.s`/`adc-imm.s`.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/sbc-opr.s`
Purpose: positive operand-form `sbc` coverage over memory, immediate, register, and register-offset forms. Symbols/config: mixed addressing plus `(34,d1)`. Dependencies/integration: addressing parser consistency. Risks/study: standard ALU coverage.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/shift.s`
Purpose: broad shift-family coverage including register-register-count, immediate-count, and memory forms. Symbols/config: `lsr/asr/lsl/asl` with suffixes and count boundaries like `#17`/`#16`. Dependencies/integration: tests count-range handling and multiple instruction formats. Risks/study: good file for shift grammar/encoding breadth.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/simple-shift.s`
Purpose: simpler shift-family counterpart focused on common register/immediate forms. Symbols/config: comment notes one short form from `lsl d5,d6,#1`. Dependencies/integration: likely targets short-encoding selection in addition to parsing. Risks/study: useful when debugging shift relaxation/encoding choice.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/single-ops.s`
Purpose: minimal inherent-op inventory. Symbols/config: `nop`, `rts`, `bgnd`, `swi`. Dependencies/integration: basic opcode table. Risks/study: overlaps `inh.s` but likely used by a different harness path.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/specd6.s`
Purpose: targeted regression around special handling of `d6` in certain encodings. Symbols/config: `cmp x,y` and `sub d6,x,y` / `sub d6,y,x`. Dependencies/integration: encoder path for a special destination register. Risks/study: tiny but probably bug-driven.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/st-large-direct.s`
Purpose: positive large-absolute-address store coverage. Symbols/config: mirrors `ld-large-direct.s` for `st` with D regs and `x/y`. Dependencies/integration: direct-address encoding selection for stores. Risks/study: good load/store symmetry check.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/st-opr.s`
Purpose: positive non-immediate store coverage across indirect, indexed, direct, and register forms. Symbols/config: includes stores of `x` and `y`. Dependencies/integration: address-mode parsing and source-register class handling. Risks/study: generic store grammar reference.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/st-s-opr.s`
Purpose: positive stores from stack pointer `s` to memory-like operands. Symbols/config: uses `(d4,s)`, `[1340]`, `(d5,y)`, `(-y)`. Dependencies/integration: special operand-class support for `s`. Risks/study: targeted.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/st-small-direct.s`
Purpose: positive direct-address store coverage using labels and small constants. Symbols/config: labels `L1/L2/L3`; mirrors `ld-small-direct.s`. Dependencies/integration: symbol-to-direct-address resolution for stores. Risks/study: useful symmetry test.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/st-xy.s`
Purpose: raw-encoding regression for storing `X` and `Y` to absolute addresses. Symbols/config: `.long` literals annotated with expected decoded forms. Dependencies/integration: encoding/disassembly validation. Risks/study: intentionally bypasses parser.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/sub-imm.s`
Purpose: positive immediate `sub` coverage across register widths and signed values. Symbols/config: labeled `start`; same matrix as `sbc-imm.s`. Dependencies/integration: immediate-width handling. Risks/study: standard ALU regression.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/sub-opr.s`
Purpose: positive operand-form `sub` coverage. Symbols/config: mixed addressing plus `(11,d3)` register-offset. Dependencies/integration: general S12Z address parsing. Risks/study: complements `add-opr.s`.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/tfr.s`
Purpose: positive transfer/zero-extend coverage across register classes. Symbols/config: label `L1`; `tfr` from D regs to `x/s/ccl/ccw/y`, plus `zex` combinations. Dependencies/integration: operand-class matrix and special register names. Risks/study: good register-transfer grammar file.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/trap.s`
Purpose: positive coverage for many legal `trap #imm` values. Symbols/config: dense list spanning multiple allowed ranges. Dependencies/integration: immediate-range validation for trap vectors. Risks/study: useful boundary inventory; explicit enumeration implies gaps are meaningful.

## `sources/binutils-gdb/gas/testsuite/gas/s12z/truncated.s`
Purpose: truncated-instruction/disassembler regression. Symbols/config: `nop` followed by raw byte `0x14`, with comment noting it is a valid instruction prefix but incomplete. Dependencies/integration: likely aimed at objdump or assembler error-on-EOF behavior. Risks/study: intentionally malformed byte stream.

## `sources/binutils-gdb/gas/testsuite/gas/s390/blank.s`
Purpose: empty-file testcase. Symbols/config: none. Dependencies/integration: assembler harness should accept a blank input without spurious output or errors. Risks/study: trivial but useful baseline.

## `sources/binutils-gdb/gas/testsuite/gas/s390/cfi-regnames-err.s`
Purpose: negative CFI testcase for invalid S/390 register names in `.cfi_register`. Symbols/config: `.cfi_startproc`/`.cfi_endproc`; bad GR/FPR/VR/AR destination names like `r16`, `f16`, `v32`, `a16`, with and without `%`. Dependencies/integration: CFI parser must validate architecture-specific regname bounds. Risks/study: precise user-facing diagnostic test.

## `sources/binutils-gdb/gas/testsuite/gas/s390/cfi-regnames.s`
Purpose: positive counterpart covering legal CFI register names on S/390. Symbols/config: four functions `gr`, `fpr`, `vr`, `ar`; each uses `.cfi_register` across the full valid register set and `.size` metadata. Dependencies/integration: validates name parsing for all architectural register classes. Risks/study: authoritative reference for accepted CFI symbolic regnames.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-g5.s`
Purpose: very broad positive opcode inventory for ESA/G5 mode. Symbols/config: function `foo`; hundreds of instructions spanning integer, FP, system, branching, storage, decimal, crypto-like, and optional-arg forms. Dependencies/integration: essentially a machine-mode opcode enablement map. Risks/study: enormous breadth but shallow semantics; best used as an “is this mnemonic legal here?” reference.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-highgprs-machinemode-0.s`
Purpose: machine-mode directive regression for disabling high GPRs in ESA context. Symbols/config: `.machinemode zarch_nohighgprs`. Dependencies/integration: assembler mode parser/state machine. Risks/study: tiny configuration test.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-highgprs-machinemode-1.s`
Purpose: machine-mode transition regression between `zarch` and `esa`. Symbols/config: two `.machinemode` directives. Dependencies/integration: assembler must allow/handle mode switches. Risks/study: simple state-transition file.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-operands.s`
Purpose: positive `.insn` operand-descriptor coverage for ESA forms. Symbols/config: `foo`; uses `e`, `ri`, `rr`, `rre`, `rrf`, `rs`, `rsi`, `rx`, `rxe`, `rxf`, `s`, `si`, `ss`, `sse`. Dependencies/integration: generic instruction-descriptor parser and operand marshalling. Risks/study: important for low-level assembler internals beyond mnemonic tables.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-reloc.s`
Purpose: relocation coverage for ESA-format S/390 objects. Symbols/config: globals `foo/bar`; exercises many relocation suffixes (`@GOT`, `@PLT`, `@GOTOFF`, `@PLTOFF`, `PC16DBL`, etc.) in instructions and data words. Dependencies/integration: relocation parser and backend emission. Risks/study: key ABI/object-format test.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-z9-109.s`
Purpose: positive opcode/mode regression for z9-109-era ESA instructions and optional operands. Symbols/config: `foo`; tests `troo/trot/trto/trtt` with and without explicit mask, and old-form `sske`. Dependencies/integration: mode-specific opcode variants and optional-argument parsing. Risks/study: comment clarifies the compatibility objective.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-z900.s`
Purpose: positive opcode inventory for z900 additions in ESA mode. Symbols/config: `foo`; includes long branches, mode-setting ops, new integer ops, relative forms, and rotate/logic additions. Dependencies/integration: machine-level opcode gating. Risks/study: breadth file similar to `esa-g5.s` but scoped to z900-era feature set.

## `sources/binutils-gdb/gas/testsuite/gas/s390/esa-z990.s`
Purpose: positive opcode inventory for z990-era ESA additions. Symbols/config: `foo`; crypto instructions (`km`, `kmc`, etc.) and one long-displacement string op. Dependencies/integration: feature gating per machine level. Risks/study: short and targeted.

## `sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-1.s`
Purpose: parser coverage for valid-ish `.machine` directive spellings, including quoted strings and repeated `+feature`/`+nofeature` modifiers. Symbols/config: `foo`; also includes unknown `foo` forms to test diagnostic handling or deferred validation. Dependencies/integration: `.machine` lexer/parser. Risks/study: syntax-focused rather than opcode-focused.

## `sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-2.s`
Purpose: negative `.machine` syntax regression with trailing `!`. Symbols/config: `.machine z13!`. Dependencies/integration: parser should reject malformed feature strings. Risks/study: tiny diagnostic case.

## `sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-3.s`
Purpose: negative `.machine` syntax regression with trailing `+`. Symbols/config: `.machine z13+`. Dependencies/integration: feature-list parser error path. Risks/study: very small.

## `sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-4.s`
Purpose: negative `.machine` feature parsing with unknown `+foo`. Symbols/config: `.machine z13+foo`. Dependencies/integration: feature-name validation. Risks/study: precise diagnostic test.

## `sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-5.s`
Purpose: negative `.machine` syntax regression with malformed feature token `vx!`. Symbols/config: `.machine z13+vx!`. Dependencies/integration: parser tokenization/validation. Risks/study: small.

## `sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-6.s`
Purpose: negative `.machine` syntax regression with dangling modifier after feature. Symbols/config: `.machine z13+vx+`. Dependencies/integration: parser robustness. Risks/study: small.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-arch12.s`
Purpose: large positive opcode inventory for z/Architecture arch12 additions. Symbols/config: `foo`; covers many vector integer/FP/packed-decimal ops, new branch-immediate aliases, arithmetic, crypto, and vector load/store forms. Dependencies/integration: machine-level opcode gating and many operand-format parsers. Risks/study: breadth-heavy feature map, not semantic validation.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-arch13.s`
Purpose: positive opcode inventory for arch13 additions. Symbols/config: `foo`; includes `not*`, `popcnt`, select instructions, vector byte-reverse/load/store variants, new string/vector conversion ops, and `kdsa`. Dependencies/integration: machine-level gating plus operand parsing across new formats. Risks/study: useful incremental feature map from arch12.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-arch14.s`
Purpose: positive opcode inventory for arch14 additions. Symbols/config: `foo`; vector decimal/floating helpers, `nnpa`, `rdp`, and some system/query instructions. Dependencies/integration: new opcode enablement and optional-arg parsing. Risks/study: concise evolutionary feature file.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-arch15.s`
Purpose: positive opcode inventory for arch15 additions. Symbols/config: `foo`; includes new vector blend/eval/quadword ops, bit deposit/extract, crypto optionals, decimal convert ops, and new address calculation ops. Dependencies/integration: feature gating for a wide mix of instruction classes. Risks/study: another breadth map with little negative coverage.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-base-index-0-err.s`
Purpose: negative parser regression around omitted/zero base and index operands in several S/390 addressing forms. Symbols/config: `foo`; comments label exact syntax errors for `mvi`, `a`, `mvc`, `unpk`, and `vgef`. Dependencies/integration: core operand parser/grammar validation. Risks/study: valuable because comments encode intended diagnostics precisely.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-base-index-0.s`
Purpose: positive/accepted syntax matrix for zero or omitted base/index components. Symbols/config: `foo`; extensive legal forms for `mvi`, `a`, `mvc`, `unpk`, and vector `vgef`, with some illegal forms commented out. Dependencies/integration: canonical reference for how GAS interprets zero/omitted components. Risks/study: high-value parser-behavior documentation file.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-insndesc.s`
Purpose: positive smoke test for selected descriptors in the generic S/390 instruction description tables. Symbols/config: `foo`; a handful of specialized mnemonics with unusual operand layouts. Dependencies/integration: tests internal insn-descriptor decoding rather than a broad feature set. Risks/study: likely bug-driven and targeted.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-machine.s`
Purpose: regression for `.machine push/pop` scoping around allowed opcodes. Symbols/config: `foo`; default `ag`, pushed `z10` block allowing `asi`, then popped block with `agf`. Dependencies/integration: machine-state stack and opcode gating. Risks/study: concise configuration integration test.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-omitted-base-index-err.s`
Purpose: negative syntax tests for omitted base/index in z/Architecture-specific operand forms. Symbols/config: `foo`; bad `clm`, `a`, `vgef`, and `mvc` examples. Dependencies/integration: operand parser diagnostics. Risks/study: targeted complement to the positive file.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-omitted-base-index.s`
Purpose: positive accepted forms for omitted base/index in common z/Architecture operands. Symbols/config: `foo`; legal `clm`, `a`, `vgef`, `mvc` examples, with illegal vector omissions commented out. Dependencies/integration: parser normalization rules. Risks/study: good concise syntax reference.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-operands.s`
Purpose: positive `.insn` descriptor coverage for z/Architecture-only formats. Symbols/config: `foo`; `rie`, `ril`, `rse`, `ssf`. Dependencies/integration: low-level instruction-descriptor parser. Risks/study: small but backend-internal.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-optargs.s`
Purpose: positive coverage for optional operands in various S/390 instructions. Symbols/config: `foo`; examples omit or include masks, base/index, and trailing immediates for `nopr`, `nop`, `cu12`, `vst`, `idte`, `ipte`, `vstm`, `risbg`, `vfae`, `vstrc`. Dependencies/integration: optional-operand parser and defaulting rules. Risks/study: strong syntax reference.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-reloc.s`
Purpose: relocation coverage for z/Architecture 64-bit forms. Symbols/config: globals `foo/bar`; tests `PC32DBL`, `PLT32DBL`, `@GOT`, `@PLT`, `@GOTOFF`, `@PLTOFF`, `@GOTPLT`, `@GOTENT`, `@GOTPLTENT`, and immediate relocations in `lgfi`. Dependencies/integration: backend relocation emission and expression handling. Risks/study: ABI-critical file.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-warn-areg-zero.s`
Purpose: warning-mode variant of zero/omitted base/index syntax coverage. Symbols/config: same accepted matrix as `zarch-base-index-0.s`, but likely run expecting warnings when `%r0`/`0` acts as omitted base. Dependencies/integration: diagnostic policy rather than pure syntax. Risks/study: important for warning behavior compatibility.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-warn-regtype-mismatch-relaxed.s`
Purpose: warning testcase for relaxed register-type mismatch handling. Symbols/config: `foo`; intentionally uses `%f` where `%r` is expected, `%r` where `%v` is expected, etc. Dependencies/integration: register-class validator under relaxed warning mode. Risks/study: contrasts with strict mode to show policy differences.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-warn-regtype-mismatch-strict.s`
Purpose: strict-mode counterpart for register-type mismatch diagnostics. Symbols/config: same bad instructions as relaxed file. Dependencies/integration: stricter diagnostic path. Risks/study: paired comparison file.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z10.s`
Purpose: positive opcode inventory for z10 additions. Symbols/config: `foo`; many compare-and-branch/jump/test forms, extended immediates, relative loads, rotate-select ops, and system instructions. Dependencies/integration: machine-level gating and many operand-format parsers. Risks/study: breadth-oriented feature map.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z13.s`
Purpose: huge positive opcode inventory for z13 vector and conditional-load/store additions. Symbols/config: `foo`; extensive vector loads/stores, arithmetic, compare, search, FP-vector, and conditional-load/store families, plus system/crypto instructions. Dependencies/integration: vector syntax, machine gating, and complex operand parsing. Risks/study: very high breadth; useful reference for z13 surface area.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z196.s`
Purpose: positive opcode inventory for z196 additions. Symbols/config: `foo`; includes high-word arithmetic, load-and-op variants, conditional loads/stores, register-3-operand forms, and many convert/FP extended forms. Dependencies/integration: machine-level gating and multiple new operand descriptors. Risks/study: large breadth map with some comments about expected warnings elsewhere.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z9-109-err.s`
Purpose: negative machine-level gating test. Symbols/config: `foo`; `flogr %r7,%r8` should be illegal here. Dependencies/integration: opcode should be rejected before later machine levels. Risks/study: tiny but precise.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z9-109.s`
Purpose: positive opcode inventory for z9-109 additions. Symbols/config: `foo`; immediates, `flogr`, new loads/stores, conversion/string ops, crypto-ish ops, and optional-arg forms. Dependencies/integration: machine-level gating and optional argument parsing. Risks/study: moderate breadth feature map.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z9-ec.s`
Purpose: positive opcode inventory for z9-EC floating-point and decimal extensions plus a few system ops. Symbols/config: `foo`; many extended FP register ops and a final `bcr` inserted for alignment reasons per comment. Dependencies/integration: machine-level gating and exact data/alignment handling. Risks/study: comment about alignment makes it partly an object-layout regression.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z900-err.s`
Purpose: negative range test for `brasl` target displacement. Symbols/config: two out-of-range relative targets from `foo`. Dependencies/integration: branch-range validation for z900 long relative branches. Risks/study: precise boundary diagnostic.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z900.s`
Purpose: positive opcode inventory for z900 64-bit z/Architecture baseline additions. Symbols/config: `foo`; extensive 64-bit arithmetic, loads/stores, compares, long branches, and relative forms. Dependencies/integration: machine-level gating and 64-bit operand parsing. Risks/study: foundational feature map.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z990-symbol-lay.s`
Purpose: symbol-resolution regression for `lay` with a far symbol. Symbols/config: `foo`, `.org 0x10000`, `bar`; `lay %r1,bar`. Dependencies/integration: relocation/range handling for long-displacement address-load. Risks/study: focused symbol-distance test.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-z990.s`
Purpose: positive opcode inventory for z990 long-displacement and related additions. Symbols/config: `foo`; many `...y` forms with `-524288` displacements, plus new system ops. Dependencies/integration: long-displacement encoding and machine gating. Risks/study: boundary-heavy because many displacements sit at the signed minimum.

## `sources/binutils-gdb/gas/testsuite/gas/s390/zarch-zEC12.s`
Purpose: positive opcode inventory for zEC12 additions. Symbols/config: `foo`; transactional-execution ops, new compare-and-branch forms, `risbgn*`, decimal convert ops, and `bprp/bpp` with labels and `@PLT`. Dependencies/integration: machine gating, branch/PLT relocation parsing, and system op formats. Risks/study: good mixed syntax/object-format file.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-arith-1.s`
Purpose: AArch64 SCFI frontend testcase for converting arithmetic instructions into generic instruction (`ginsn`) form. Symbols/config: function `foo`; stack-pointer arithmetic, register-offset adds/subs, extended-register forms, and `ret`. Dependencies/integration: SCFI/ginsn analysis of SP-affecting arithmetic. Risks/study: comments are sparse; study which ops should be tracked as CFA-relevant versus ignored.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-cofi-1.s`
Purpose: AArch64 SCFI/ginsn change-of-flow coverage, especially graceful handling of indirect control flow. Symbols/config: `foo`; `bl`, direct `b`, indirect `br`, `blr`, `ret`. Dependencies/integration: CFG builder and ginsn creator should not crash on unsupported indirect branches. Risks/study: indirect edges are intentionally problematic for full SCFI.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-ldst-1.s`
Purpose: AArch64 SCFI/ginsn coverage for many load/store shapes, especially writeback on `sp`. Symbols/config: `foo`; pre/post-indexed `stp/ldp/ldr/str`, FP/vector widths, store-tag instructions, `ldpsw/ldrsw`, signed-extending loads, and byte/halfword forms. Dependencies/integration: SCFI must synthesize stack-pointer arithmetic from writeback forms. Risks/study: high-value input for CFA tracking logic.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-misc-1.s`
Purpose: AArch64 SCFI/ginsn graceful-handling test for misc instructions and unsupported-but-legal syntax. Symbols/config: `symbol` data plus function `foo`; `adrp`, `movk`, `prfm`, MTE instructions, `addg`, sign/zero register cases, and loads that should not imply callee-save restores. Dependencies/integration: ginsn creator must ignore or conservatively handle many non-CFA-affecting ops. Risks/study: comments document subtle non-restore cases.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-callee-saved-fp-1.s`
Purpose: positive SCFI synthesis testcase for callee-saved FP register saves/restores using `d` registers. Symbols/config: `foo` with explicit `.cfi_*`; saves x29/x30 and `d8..d15` via `str/stp`, then restores them. Dependencies/integration: SCFI should infer/validate CFI state transitions for FP callee-saves. Risks/study: strong reference for DWARF register numbers `72..79`.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-callee-saved-fp-2.s`
Purpose: same as previous, but with `q8..q15` full SIMD registers. Symbols/config: larger frame size and corresponding `.cfi_offset` values. Dependencies/integration: SCFI must treat Q-register saves/restores correctly. Risks/study: useful width variant.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cb-1.s`
Purpose: SCFI CFG test for compare-and-branch and test-bit-branch instructions. Symbols/config: loop labels `.L7/.L10`; `cbnz`, `cbz`, `tbnz`, `ret`. Dependencies/integration: CFG creation across multiple conditional branch forms. Risks/study: simple control-flow exercise.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-1.s`
Purpose: positive SCFI CFG and forward-state propagation testcase with loop and multiple internal branches. Symbols/config: `foo`; standard frame setup, loop over GOT-like structure, call to `strcmp`, shared epilogue with CFI restore directives. Dependencies/integration: CFG builder plus forward SCFI state merging. Risks/study: good realistic function-shape example.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-2.s`
Purpose: backward-flow SCFI testcase requiring synthesized `.cfi_remember_state/.cfi_restore_state`. Symbols/config: `foo`; duplicated epilogues under different branch outcomes. Dependencies/integration: SCFI pass must infer equivalent CFI states across control-flow joins/splits. Risks/study: comments explain the optimization/correctness goal.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-3.s`
Purpose: CFG creation testcase where a basic block may contain only a symbol ginsn. Symbols/config: `main`; branch structure with labels `.L2/.L3/.L5` and standard epilogue. Dependencies/integration: CFG should include fallthrough through label-only blocks. Risks/study: subtle for internal IR builders.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-4.s`
Purpose: forward-flow SCFI testcase where one path saves/restores `x19` and another does not before merging at exit. Symbols/config: `foo`; explicit CFI reset at `.L3` before branch to shared epilogue. Dependencies/integration: state merging and path-sensitive callee-save tracking. Risks/study: good example of manual CFI repair around asymmetric control flow.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cond-br-1.s`
Purpose: SCFI coverage for ordinary conditional branches. Symbols/config: `foo`; `bge`, `ble`, `bne`, then shared label and `ret`. Dependencies/integration: CFG branch decoding for condition-code branches. Risks/study: minimal branch inventory.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-1.s`
Purpose: diagnostic testcase for unsupported/invalid stack save form. Symbols/config: `foo`; `str x19,[sp,x1]` only. Dependencies/integration: SCFI should reject non-constant stack offset usage. Risks/study: tiny but precise failure case.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-2.s`
Purpose: diagnostic testcase for unreachable code and CFG exclusion after an unconditional branch. Symbols/config: `foo`; code at `.L2` should be unreachable, while `.L1` contains the real epilogue and CFI restores. Dependencies/integration: CFG builder and warning emission. Risks/study: comments clarify the expected unreachable-block warning.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-3.s`
Purpose: diagnostic testcase for branch-to-symbol-plus-addend making CFG construction ineligible. Symbols/config: `foo`; `b symbol+1`. Dependencies/integration: SCFI should bail out when target analysis is ambiguous. Risks/study: intentionally tiny unsupported-pattern file.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldrp-1.s`
Purpose: positive SCFI testcase for many `ldp/ldr` restore patterns of callee-saved GPRs. Symbols/config: `foo`; saves `x19..x27` after frame setup, later restores them with matching `.cfi_restore`s. Dependencies/integration: SCFI recognition of stack-based restores via pair and scalar loads. Risks/study: key baseline for AArch64 callee-save restoration.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldrp-2.s`
Purpose: positive SCFI testcase for post-indexed `ldr` restoring frame records. Symbols/config: `foo`; after switching to SP-based CFA, `ldr x29,[sp],8` and `ldr x30,[sp],120` update offsets. Dependencies/integration: SCFI must update CFA offset after post-indexed loads. Risks/study: targeted writeback restore case.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldstnap-1.s`
Purpose: SCFI testcase nominally about `ldnp/stnp`, though visible code uses regular `stp/ldp/ldr`. Symbols/config: frame setup, save/restore of `x19/x20`, then post-indexed reload of frame record. Dependencies/integration: general restore tracking and SP writeback. Risks/study: filename suggests broader intent than the visible snippet.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-strp-1.s`
Purpose: positive SCFI testcase for `str/stp` save patterns plus unrelated stores that must not create CFI save records. Symbols/config: `foo`; saves x29/x30 and x19..x27, then stores `w0/wzr` as non-callee-save data. Dependencies/integration: SCFI must distinguish callee-saved register spills from arbitrary stack stores. Risks/study: especially useful for false-positive avoidance.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-strp-2.s`
Purpose: SCFI testcase for post-indexed store that corrupts the stack layout in unusual ways. Symbols/config: `foo`; `str x27,[sp],80` after frame setup, then normal frame teardown. Dependencies/integration: SCFI should handle or conservatively interpret SP-changing stores when CFA is FP-based. Risks/study: intentionally odd, comment notes it is “only for testing purposes”.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-unsupported-1.s`
Purpose: unsupported-pattern testcase for dynamic stack allocation via register value. Symbols/config: `foo`; `mov x16,4384`, `sub sp,sp,x16`, later `add sp,sp,x16`. Dependencies/integration: current SCFI lacks dataflow to prove stack size from register-held constants. Risks/study: comments clearly state the limitation.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-unsupported-2.s`
Purpose: unsupported-pattern testcase for SVE callee-saved Z-register stack ops. Symbols/config: `foo`; `st1d z8.d,p2,[sp,#1,mul vl]`. Dependencies/integration: SCFI currently does not model SVE vector saves. Risks/study: exact unsupported feature marker.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-add-1.s`
Purpose: x86-64 ginsn translation coverage for many `add`/`adc` forms, including unsupported or odd 64-bit-mode cases. Symbols/config: `foo`; stack-affecting adds, memory adds, symbol operands, and `{load}` decorator. Dependencies/integration: x86-to-ginsn translator should classify SP-affecting arithmetic and ignore irrelevant forms safely. Risks/study: mixed-validity set is deliberate for translator robustness.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-cofi-1.s`
Purpose: x86-64 ginsn change-of-flow coverage, especially indirect control flow. Symbols/config: `foo`; `loop`, indirect `jmp/call`, `jecxz`, conditional jump, `notrack` prefix. Dependencies/integration: CFG/ginsn layer must not break on unsupported indirect edges or special prefixes. Risks/study: strong robustness file.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-dw2-regnum-1.s`
Purpose: ginsn API coverage for DWARF register-number mapping across x86 register aliases and widths. Symbols/config: `foo`; many byte/word/dword/qword register names, `spl`, `r8w`, RIP/EIP-relative forms, and SP/BP arithmetic. Dependencies/integration: register-class-to-DWARF mapping and x86 parser alias handling. Risks/study: great reference for register-name coverage; some names like `axl` look intentionally exotic for error-path testing.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-lea-1.s`
Purpose: x86-64 ginsn translation coverage for `lea` addressing variants. Symbols/config: `foo`; symbolic, immediate-like, RIP-relative, scaled index, and `.allow_index_reg` cases using `%riz`. Dependencies/integration: translator must understand which `lea` forms behave like register moves/address calcs relevant to CFA. Risks/study: useful for x86 address-form normalization.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-pop-1.s`
Purpose: x86-64 ginsn translation coverage for many `pop` forms. Symbols/config: `foo`; segment pops, `popfw`, memory destinations, symbol destination, and register pop. Dependencies/integration: translator must classify stack increments and restore-like pops without crashing on uncommon forms. Risks/study: broad stack-pop inventory.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-push-1.s`
Purpose: x86-64 ginsn translation coverage for many `push` forms. Symbols/config: `foo`; segment pushes, immediate, memory, `pushfw`, symbol, and register forms. Dependencies/integration: translator must classify stack decrements across all legal push encodings. Risks/study: broad stack-push inventory.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-add-1.s`
Purpose: simplest positive SCFI testcase for stack-pointer increment via `addq`. Symbols/config: `foo`; `.cfi_startproc`, `addq $8,%rsp`, `.cfi_def_cfa_offset 0`, `ret`. Dependencies/integration: SCFI should reconcile explicit CFI with direct SP adjustment. Risks/study: tiny baseline.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-add-2.s`
Purpose: richer SCFI testcase where CFA is FP-based and SP arithmetic should be tolerated. Symbols/config: read-only object `simd_cmp_op`, function `foo` with saves of `%rbp/%r12`, SP arithmetic, memory adds, symbol adds, restore/pop/leave. Dependencies/integration: SCFI must distinguish benign SP manipulation under FP-based tracking from unsupported cases. Risks/study: comments document intended allowances and translator-only non-errors.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-asm-marker-1.s`
Purpose: SCFI testcase for hot/cold function splitting across sections with multiple `.cfi_startproc` blocks. Symbols/config: `foo` in `.text`, `foo.cold` in `.text.unlikely`, size directives placed after section switches. Dependencies/integration: SCFI/FDE generation must respect function/section boundaries. Risks/study: important for real-world compiler-emitted split functions.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-asm-marker-2.s`
Purpose: SCFI testcase for a function lacking explicit `.size`. Symbols/config: `foo` with `.cfi_startproc`/`.cfi_endproc`, no terminator size directive. Dependencies/integration: function-boundary inference for SCFI. Risks/study: minimal but practical.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-asm-marker-3.s`
Purpose: SCFI testcase for interleaved `.text` and `.rodata` within a function body. Symbols/config: `main`; section switch to emit constants, then resumes code and normal epilogue. Dependencies/integration: SCFI must ignore non-code sections and continue the same function correctly. Risks/study: realistic and important for mixed-section assembly.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-bp-sp-1.s`
Purpose: positive SCFI testcase for switching CFA tracking from `%rsp` to `%rbp` and back. Symbols/config: `foo`; standard frame setup, manual `mov %rbp,%rsp`, `pop %rbp`, `ret`. Dependencies/integration: CFA-register transition logic. Risks/study: clean baseline.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-bp-sp-2.s`
Purpose: more realistic SCFI testcase for switching to FP-based CFA after several pushes and local stack allocation. Symbols/config: `foo`; saves `%r14/%r13/%r12/%rbp/%rbx`, allocates locals, sets `%rbp=%rsp`, then unwinds with careful `.cfi_def_cfa_offset` updates. Dependencies/integration: SCFI must recover correct CFA when switching back to SP tracking after pops. Risks/study: very useful real-prologue model.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-1.s`
Purpose: positive SCFI testcase for simple callee-saved push/pop restore tracking. Symbols/config: `foo`; pushes `%rax`, `%rbx`, `%rbp`, then pops/restores them with matching CFI. Dependencies/integration: core save/restore recognition. Risks/study: straightforward baseline.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-2.s`
Purpose: SCFI testcase showing that extra pushes of already-live callee-saved regs should not create new save records. Symbols/config: `foo`; saves `%r12/%r13`, mutates `%r13`, pushes `%r13` and `%rax`, later adjusts `%rsp` and pops canonical restores. Dependencies/integration: save-stack model must track the original callee-save location, not every push. Risks/study: subtle false-positive avoidance case.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-3.s`
Purpose: similar to previous but with explicit intermediate pops before true restores. Symbols/config: `foo`; extra pushes then pops `%rax`/`%r13`, then final restore pops. Dependencies/integration: SCFI must avoid misidentifying the intermediate pop as the official restore. Risks/study: subtle stack-state sequencing test.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-4.s`
Purpose: realistic SCFI testcase from compiled code with callee-saved regs used as scratch and stored locals. Symbols/config: `byte_insert_op1`; saves `%rbp/%r12/%rbx`, uses stack locals, loads `%rbx` from memory in a way that must not count as restore, then normal epilogue. Dependencies/integration: restore detection must use saved-slot provenance, not raw register writes. Risks/study: important false-positive control file.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-1.s`
Purpose: positive SCFI CFG testcase with one dominator block and two exits. Symbols/config: `main`; saves `%rbx`, calls `fopen/ferror/fclose`, uses `.cfi_remember_state/.cfi_restore_state` across the early-return path. Dependencies/integration: CFG plus CFI-state branching/merging. Risks/study: realistic control-flow example.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-2.s`
Purpose: CFG testcase for a function ending in non-returning call (`exit`). Symbols/config: `main`; standard frame, `call foo`, then `call exit`, no `ret`. Dependencies/integration: SCFI/CFG should accept functions without terminal return instruction. Risks/study: useful non-returning control-flow case.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-3.s`
Purpose: CFG testcase with direct `jmp` to other functions and to a label defined in another function. Symbols/config: functions `foo_handler` and `bar`; local labels `.L2/.L3/.L5`. Dependencies/integration: CFG should not spuriously warn about unresolved external jump targets. Risks/study: odd but realistic tail-call/control-transfer patterns.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-4.s`
Purpose: SCFI CFG testcase with remembered state and a tail jump on one exit path. Symbols/config: `foo_handler`; saves `%rbx`, allocates stack, branches among `.L1/.L12/.L13`, and tail-jumps to `xstrdup`. Dependencies/integration: CFG plus CFI-state restoration across return and tail-call exits. Risks/study: good multi-exit real-world shape.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-5.s`
Purpose: compact CFG testcase with duplicated epilogue and explicit remember/restore state. Symbols/config: `foo`; branches between `.L1` and `.L2`, one path calls `bar` before return. Dependencies/integration: state restoration across branch reconvergence. Risks/study: small but representative.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfi-label-1.s`
Purpose: positive testcase for `.cfi_label` directives inside a function. Symbols/config: global `cfi1`, local `cfi2`, `.Lcfi3`; stack adjustment at end. Dependencies/integration: assembler should emit/track CFI labels without confusing function state. Risks/study: useful for tooling consuming fine-grained unwind markers.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfi-sections-1.s`
Purpose: positive testcase for `.cfi_sections .sframe` with SCFI. Symbols/config: `foo`; ordinary frame setup/teardown, but CFI output is directed to `.sframe`. Dependencies/integration: interaction between SCFI synthesis and alternate unwind-section selection. Risks/study: configuration-focused.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-diag-1.s`
Purpose: diagnostic testcase where `%rbp`-based CFA becomes untraceable after arithmetic on `%rbp`. Symbols/config: `foo`; standard frame, then `addq %rax,%rbp`, later `pop %rbp`. Dependencies/integration: SCFI should warn/error because CFA can no longer be recovered from FP. Risks/study: very clear unsupported-pattern example.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-diag-2.s`
Purpose: diagnostic testcase for asymmetrical restore ordering. Symbols/config: `foo`; saves `%r12/%rbx`, but pops `%r12` then `%rbx` after local deallocation. Dependencies/integration: SCFI should warn that restore order does not match save-stack expectations. Risks/study: comment states the intent directly.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-dyn-stack-1.s`
Purpose: realistic dynamic-stack-allocation testcase. Symbols/config: `foo`; saves `%r13/%r12/%rbx`, loops allocating aligned dynamic chunks on `%rsp`, then restores from `%rbp`-relative position. Dependencies/integration: SCFI must tolerate temporary dynamic `%rsp` changes when `%rbp` anchors CFA. Risks/study: important real-world pattern.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-enter-1.s`
Purpose: SCFI coverage for `enter`/`leave`. Symbols/config: `foo`; `enter $0,$0`, save/restore `%rbx`, then `leave` and `ret`. Dependencies/integration: SCFI must model x86 macro-instructions affecting frame state. Risks/study: uncommon but important ABI pattern.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-fp-diag-2.s`
Purpose: warning testcase for a likely false positive asymmetrical restore around `%rbx` used as scratch while FP-based CFA is active. Symbols/config: `foo`; realistic compiled-code shape, comment explains the warning is noisy rather than truly wrong. Dependencies/integration: SCFI heuristic warning behavior. Risks/study: useful to judge warning precision.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-1.s`
Purpose: positive SCFI testcase for manual save/restore via stack slots and indirect `movq`. Symbols/config: `foo`; allocates 56 bytes, uses `.cfi_rel_offset` for `%rbx/%rbp/%r12..%r15`, later restores via loads from `%rsp` offsets. Dependencies/integration: SCFI must recognize indirect memory moves as callee-save spills/restores. Risks/study: strong hand-written assembly reference.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-2.s`
Purpose: positive SCFI testcase for BP-relative indirect saves/restores. Symbols/config: `foo`; frame setup, `subq $16,%rsp`, stores `%rbx/%r12` at `-16/-8(%rbp)`, restores them, then tears down frame. Dependencies/integration: SCFI handling of FP-relative spill slots. Risks/study: clean baseline for indirect save/restore.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-3.s`
Purpose: positive SCFI testcase for SP-relative indirect saves/restores while FP anchors the CFA. Symbols/config: `foo`; after allocating 16 bytes, stores `%rbx/%r12` at `(%rsp)` and `8(%rsp)`, later restores them. Dependencies/integration: SCFI must reconcile SP-relative slots using known CFA offset. Risks/study: complements BP-relative variant.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-4.s`
Purpose: warning testcase where an apparent restore load is actually arbitrary memory use because `%rbp` is no longer a frame anchor for that purpose. Symbols/config: `foo`; after many saves and local allocation, `movq 32(%rbp),%r15` is commented as not a true restore. Dependencies/integration: SCFI should warn about asymmetrical restore. Risks/study: important heuristic-boundary example.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-5.s`
Purpose: variant of manual save/restore via `%rax`-aliased stack pointer. Symbols/config: `foo`; allocates 56 bytes, copies `%rsp` to `%rax`, stores `%rbx/%rbp/%r12` via `%rax`, later restores via `%rax/%rsp`. Dependencies/integration: SCFI handling of indirect stack-base aliases. Risks/study: more complex than raw `%rsp`-relative stores because base aliasing is involved.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-lea-1.s`
Purpose: positive SCFI testcase for `lea` acting like frame-pointer establishment and dynamic address arithmetic. Symbols/config: `foo`; `lea (%rsp),%rbp` after `push %rbp`, later several non-CFA-affecting `lea`s, then `leaq -8(%rbp),%rsp` for teardown. Dependencies/integration: SCFI must treat some `lea` as CFA register moves and others as ordinary arithmetic. Risks/study: important because optimizers often canonicalize `mov` into `lea`.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-leave-1.s`
Purpose: positive SCFI testcase for `leave` with saved callee-saved register. Symbols/config: `foo`; standard frame, extra push/pop of `%rbx`, `leave`, `ret`. Dependencies/integration: x86 macro-instruction modeling in SCFI. Risks/study: baseline counterpart to `enter-1.s`.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushq-1.s`
Purpose: positive SCFI testcase covering many legal `pushq` forms. Symbols/config: `foo`; pushes register, memory, large immediate, segment registers, flags. Dependencies/integration: SCFI must increment CFA offset correctly regardless of push source kind. Risks/study: broad push inventory.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushsection-1.s`
Purpose: SCFI testcase for `.pushsection` creating a separate function/FDE while preserving the outer function state. Symbols/config: `foo` in `.text`, nested `foo2` in `.text2` with its own `.cfi_startproc`, then outer epilogue resumes. Dependencies/integration: function boundary tracking across pushed sections. Risks/study: very important for assembler state isolation.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushsection-2.s`
Purpose: `.pushsection` testcase where nested code is not marked as a function for SCFI. Symbols/config: outer `foo` has CFI; inner `.text2` block lacks active `.cfi_startproc` and should not contribute ginsns to `foo`. Dependencies/integration: section isolation in SCFI analysis. Risks/study: complementary negative/inert case.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-selfalign-func-1.s`
Purpose: SCFI testcase for self-aligning functions that mask `%rsp` to 16-byte alignment. Symbols/config: `self_aligning_foo`; after normal frame setup, `andq $-16,%rsp`, local allocation, `leave`, and manually noted CFI expectations. Dependencies/integration: SCFI should accept untraceable `%rsp` after alignment when `%rbp` anchors CFA. Risks/study: realistic compiler pattern.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-simple-1.s`
Purpose: very simple SCFI smoke test. Symbols/config: `foo`; `pushq %rbp` then immediate `ret` without full teardown. Dependencies/integration: SCFI tolerance of odd but syntactically valid function bodies. Risks/study: comment notes it is weird but currently accepted.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-simple-2.s`
Purpose: simple SCFI testcase using numeric DWARF register numbers in CFI directives. Symbols/config: `foo`; push/pop `%rbp`, `.cfi_offset 6,-16`, `.cfi_restore 6`. Dependencies/integration: numeric-register CFI parsing with SCFI. Risks/study: compact compatibility check.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-sub-1.s`
Purpose: positive SCFI testcase for large immediate stack allocation via `subq`. Symbols/config: `foo`; `subq $120008,%rsp`, `.cfi_def_cfa_offset 120016`. Dependencies/integration: large CFA offset tracking. Risks/study: boundary-ish stack-size test.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-sub-2.s`
Purpose: SCFI testcase where register-based SP manipulation is allowed after switching to FP-based tracking, while other `sub` forms should simply translate without issue. Symbols/config: `foo`; frame setup, `subq %rax,%rsp`, later `addq %rax,%rsp`, memory subtracts, `leave`. Dependencies/integration: CFA model versus generic ginsn translation. Risks/study: comments clearly split supported and irrelevant behaviors.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-1.s`
Purpose: unsupported-mode testcase for SCFI under `--32` or `--x32`. Symbols/config: tiny function with `pushq %rbp` and `ret`. Dependencies/integration: SCFI gating by ABI/mode rather than instruction content. Risks/study: configuration guard.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-2.s`
Purpose: unsupported-pattern testcase for SP manipulation without FP-based CFA. Symbols/config: `foo`; `addq %rax,%rsp`, then `push %rdi`, `leave`. Dependencies/integration: SCFI should reject arbitrary `%rsp` arithmetic when CFA is SP-based. Risks/study: clear minimal failure.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-3.s`
Purpose: unsupported-pattern testcase for direct `movq %rax,%rsp` without FP-based tracking. Symbols/config: `foo`; move to `%rsp`, `push`, `leave`, `ret`. Dependencies/integration: SCFI must reject untraceable SP assignment. Risks/study: minimal failure pattern.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-4.s`
Purpose: unsupported-pattern testcase where FP-based tracking exists but `%rsp` is clobbered before a subsequent callee-save push. Symbols/config: `foo`; normal frame setup, `movq %rax,%rsp`, then `push %rbx`. Dependencies/integration: SCFI should reject because later stack save cannot be located reliably. Risks/study: good subtle limitation case.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-cfg-1.s`
Purpose: unsupported CFG testcase with an indirect jump table. Symbols/config: `foo`; switch-like table `.L4` and indirect `jmp *%rax`, then multiple labeled cases. Dependencies/integration: SCFI currently refuses CFG construction with indirect jumps. Risks/study: comments explain future possible directive-assisted support.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-cfg-2.s`
Purpose: unsupported CFG testcase for direct branch to symbol-plus-addend. Symbols/config: `foo`; `jmp RangeLimit+1`. Dependencies/integration: nonzero addend complicates target analysis, so SCFI should skip the function. Risks/study: minimal unsupported-pattern marker.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-drap-1.s`
Purpose: unsupported-pattern testcase for DRAP-style dynamic realigned argument pointer usage. Symbols/config: `drap_foo`; uses `%r10` as CFA base temporarily, aligns `%rsp`, pushes saved return address from `%r10`, later restores many regs. Dependencies/integration: SCFI cannot currently model alternate CFA base plus aligned-but-untraceable `%rsp`. Risks/study: comments detail both unsupported reasons.

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-insn-1.s`
Purpose: unsupported-instruction testcase for APX instructions and hand-crafted `.insn`. Symbols/config: `foo`; `pop2p`, `pop2`, `push2`, `push2p`, 3-operand `adc`, and raw `.insn`. Dependencies/integration: SCFI/ginsn layer should reject or ignore unknown/unsupported instruction semantics. Risks/study: explicit unsupported frontier.

## `sources/binutils-gdb/gas/testsuite/gas/score/addi.s`
Purpose: S+core relaxation testcase for `addi.c` versus compressed `addei!`/`subei!`. Symbols/config: macro `tran1632` emits aligned pairs and comments describe transform conditions (`r0-r15`, power-of-two immediates). Dependencies/integration: assembler relaxation/compression pass and register/immediate eligibility logic. Risks/study: comments are the key specification here.

## `sources/binutils-gdb/gas/testsuite/gas/score/arith_32.s`
Purpose: S+core relaxation coverage for arithmetic ops and `addi`. Symbols/config: includes `relaxation_macro.h`; macro `_arith_op_pattern` tests 32-bit forms, transform candidates, and “shouldn’t alter” cases. Dependencies/integration: macro-driven relaxation harness. Risks/study: good canonical pattern file for this subdirectory.

## `sources/binutils-gdb/gas/testsuite/gas/score/b.s`
Purpose: S+core branch relaxation testcase for `b` versus `b!`. Symbols/config: macro `tran` emits transform/no-transform blocks around label `L1`. Dependencies/integration: branch-range-based 32b<->16b relaxation. Risks/study: concise and comment-rich.

## `sources/binutils-gdb/gas/testsuite/gas/score/bit_32.s`
Purpose: S+core relaxation coverage for bit ops and `bittst`. Symbols/config: includes macro `_bit_op_pattern`, tests transform candidates and non-transform cases, plus standalone `bittst` block. Dependencies/integration: compression/relaxation based on register range and bit immediate. Risks/study: macro style mirrors arithmetic/logical tests.

## `sources/binutils-gdb/gas/testsuite/gas/score/bittst.s`
Purpose: S+core dedicated relaxation test for `bittst.c` <-> `bittst!`. Symbols/config: two macros `tran3216` and `tran1632` with many candidate/non-candidate cases and alignment. Dependencies/integration: both compression and decompression relax paths. Risks/study: comments specify register-range constraints clearly.

## `sources/binutils-gdb/gas/testsuite/gas/score/br.s`
Purpose: S+core relaxation testcase for `br/brl` versus compressed forms. Symbols/config: `tran3216`/`tran1632` macros with aligned transform/no-transform sequences. Dependencies/integration: register-range-based relaxation. Risks/study: straightforward pattern file.

## `sources/binutils-gdb/gas/testsuite/gas/score/branch_32.s`
Purpose: comprehensive S+core branch relaxation coverage. Symbols/config: several macros for plain branches, register branches, compare-and-branch patterns, local labels, and `.skip`-controlled distance boundaries. Dependencies/integration: relaxation engine must choose 16b or 32b encodings based on exact reach and operand constraints. Risks/study: one of the most informative score tests due to explicit boundary engineering.

## `sources/binutils-gdb/gas/testsuite/gas/score/cmp_32.s`
Purpose: S+core relaxation coverage for `cmp.c/cmp!` and `cmpi.c/cmpi!`. Symbols/config: includes positive candidates, macro-based transform pair, and explicit non-transform edge cases. Dependencies/integration: compression eligibility on register range and immediate range. Risks/study: concise boundary file.

## `sources/binutils-gdb/gas/testsuite/gas/score/ldi.s`
Purpose: S+core relaxation testcase for `ldi` <-> `ldiu!`. Symbols/config: `tran3216`/`tran1632` macros with comments defining eligibility (`r0-r15`, immediate `0..255`). Dependencies/integration: immediate-range and register-range relaxation. Risks/study: good simple spec-by-example.

## `sources/binutils-gdb/gas/testsuite/gas/score/load_store_32.s`
Purpose: S+core relaxation coverage for load/store, immediate loads, and stack-like pop/push patterns. Symbols/config: macro `_ls_op_pattern`; tests `lw/sw` compressed offset forms, `ldi` compression, and `lw/sw` post/pre-index patterns mapping to `pop!/push!`. Dependencies/integration: relaxation engine across multiple instruction families. Risks/study: valuable because it mixes classic compression with semantic aliases.

## `sources/binutils-gdb/gas/testsuite/gas/score/logical_32.s`
Purpose: S+core relaxation coverage for logical ops `and/or`. Symbols/config: macro `_logical_op_pattern` with candidate and non-candidate cases. Dependencies/integration: compression based on register-range constraints. Risks/study: mirrors arithmetic test structure.

## `sources/binutils-gdb/gas/testsuite/gas/score/ls32ls16.s`
Purpose: S+core relaxation testcase for plain load/store 32b<->16b forms with zero offsets. Symbols/config: macros `tran3216`/`tran1632`; uses `.space/.fill/.org` to vary placement and maybe alignment. Dependencies/integration: register-range plus zero-offset compression eligibility. Risks/study: comments define exact constraints; placement directives may probe alignment/relax layout interactions.

## `sources/binutils-gdb/gas/testsuite/gas/score/ls32ls16p.s`
Purpose: S+core relaxation testcase for “p” compressed load/store forms using `r2` and scaled offsets. Symbols/config: macros parameterized by shift to cover word/halfword/byte variants. Dependencies/integration: relaxation depends on base register fixed to `r2`, offset scaling, and 5-bit field constraints. Risks/study: comments give the encoding contract directly.

## `sources/binutils-gdb/gas/testsuite/gas/score/move.s`
Purpose: S+core relaxation coverage for `mv`, `mv!`, `mhfl!`, and `mlfh!`. Symbols/config: several aligned blocks testing both directions and no-transform cases. Dependencies/integration: register-range/class-based relaxation between full and compressed/high-low register transfer forms. Risks/study: rich because three related compressed forms are covered.

## `sources/binutils-gdb/gas/testsuite/gas/score/mv_32.s`
Purpose: concise S+core relaxation coverage for `mv` <-> `mv!`. Symbols/config: candidate pair plus non-candidate register-range cases. Dependencies/integration: simple compression eligibility check. Risks/study: small baseline.

## `sources/binutils-gdb/gas/testsuite/gas/score/nop.s`
Purpose: S+core relaxation testcase for `nop` <-> `nop!`. Symbols/config: macro `tran` includes transform and non-transform blocks separated by alignment and arithmetic filler instructions. Dependencies/integration: no-operand instruction relaxation and surrounding-layout effects. Risks/study: comments define both directions.

## `sources/binutils-gdb/gas/testsuite/gas/score/postlw.s`
Purpose: S+core relaxation testcase for post-increment `lw` mapping to `pop!`. Symbols/config: `tran3216`/`tran1632` macros with base-register and offset eligibility comments. Dependencies/integration: semantic alias relaxation based on exact `+4` displacement and register class. Risks/study: clear contract-by-comment.

## `sources/binutils-gdb/gas/testsuite/gas/score/pr32700.s`
Purpose: tiny regression likely for a parsing/relocation bug in `lbu r7,dwarf_reg_size_table`. Symbols/config: `.text` and one instruction referencing a symbol directly. Dependencies/integration: symbol operand parsing or relocation emission. Risks/study: bug-driven micro-test.

## `sources/binutils-gdb/gas/testsuite/gas/score/presw.s`
Purpose: S+core relaxation testcase for pre-decrement `sw` mapping to `push!`. Symbols/config: macros mirror `postlw.s`, but with `-4` offset. Dependencies/integration: semantic alias relaxation conditions for pushes. Risks/study: clear paired file.

## `sources/binutils-gdb/gas/testsuite/gas/score/rD_rA.s`
Purpose: S+core relaxation coverage for unary/register-pair ops `not.c`, `neg.c`, `cmp.c`. Symbols/config: `tran3216`/`tran1632` macros with register-range boundary cases. Dependencies/integration: compressed encoding eligibility based on low-register sets. Risks/study: standard pattern file.

## `sources/binutils-gdb/gas/testsuite/gas/score/rD_rA_BN.s`
Purpose: S+core relaxation coverage for bit and shift-immediate ops with one register and one bit-count/immediate. Symbols/config: tests `bitclr/bitset/bittgl/slli/srli` families in both directions. Dependencies/integration: compression eligibility based on low regs and bit-count fit. Risks/study: comment-rich and representative.

## `sources/binutils-gdb/gas/testsuite/gas/score/rD_rA_rB.s`
Purpose: S+core relaxation coverage for three-register arithmetic/logical/shift ops collapsing to compressed two-operand forms. Symbols/config: extensive macro-based test over `addc.c`, `sub.c`, `and.c`, `or.c`, `xor.c`, `sra.c`, `srl.c`, `sll.c`. Dependencies/integration: assembler must detect `rD==rA` patterns and low-register eligibility. Risks/study: high-value rule-encoding test.

## `sources/binutils-gdb/gas/testsuite/gas/score/relaxation_macro.h`
Purpose: shared helper macros for S+core relaxation tests. Symbols/config: `_tran`, `tran_16_32`, `insn_16`, `insn_32` built with `.balign 2` and `.irp`. Dependencies/integration: reused by many `*_32.s` files to generate transform matrices. Risks/study: central harness scaffolding; subtle macro bugs would affect many tests.

## `sources/binutils-gdb/gas/testsuite/gas/score/shift_32.s`
Purpose: S+core relaxation coverage for `slli/srli` immediate shifts. Symbols/config: macro `_shift_op_pattern` with candidate and non-candidate cases. Dependencies/integration: low-register and immediate-fit compression rules. Risks/study: concise baseline.

## `sources/binutils-gdb/gas/testsuite/gas/score/syscontrol_32.s`
Purpose: S+core relaxation coverage for `sdbbp` and `nop`. Symbols/config: candidate 32-bit forms plus transform pairs to `sdbbp!` and `nop!`. Dependencies/integration: system-control instruction relaxation. Risks/study: small but directly checks special no-operand/debug op compression.

## `sources/binutils-gdb/gas/testsuite/gas/score/tcond.s`
Purpose: S+core relaxation testcase for many trap/test-condition mnemonics and `sdbbp`. Symbols/config: macro `tran`; enumerates `tset`, `tcs`, `tcc`, `tgtu`, `teq`, `tne`, etc., each against `*!` compressed form. Dependencies/integration: opcode-family-wide no-operand compression. Risks/study: broad mnemonic inventory.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh-dsp.s`
Purpose: generated positive instruction inventory for SH-DSP architecture and inherited ancestors. Symbols/config: label `sh_dsp`; every line pairs an example mnemonic with the original opcode-table comment after `;!`. Dependencies/integration: generated from `sh-opc.h` via `sh-opc-gen-as.pl`, so it validates the assembler accepts the full advertised architecture surface. Risks/study: generated breadth file, excellent for legal-opcode reference but not for semantics.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh-opc-gen-as.pl`
Purpose: generator script that parses `opcodes/sh-opc.h` and emits per-architecture assembly inventories. Symbols/config: extracts `arch_*_up` inheritance, instruction comment blocks, rewrites placeholders (`<REG_N>`, `<imm>`, DSP regs, PC-relative disps), builds ancestry closure, and writes `*.s` files with introduced/inherited sections. Dependencies/integration: depends on `sh-opc.h` comment/initializer formatting; central to maintaining generated SH tests. Risks/study: parsing is regex-heavy and format-fragile, but comments explain the workflow well.

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh.s`
Purpose: generated positive instruction inventory for base SH architecture. Symbols/config: label `sh`; contains all instructions introduced into `sh`, each with source opcode-table annotation. Dependencies/integration: output of `sh-opc-gen-as.pl`, validating base-arch opcode availability. Risks/study: good legal-syntax catalog; generated nature means behavior is only as good as the parser script and opcode table.

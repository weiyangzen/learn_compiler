## `sources/llvm-project/llvm/test/MC/RISCV/rv64ih-valid.s`
MC coverage for RV64-only hypervisor load/store forms `hlv.wu`, `hlv.d`, and `hsv.d` under `-mattr=+h`, with both assembly encoding checks and object/disassembly round-trips. It also hard-checks RV32 rejection messages, so its integration role is feature gating for `H` plus `RV64I`; study the dual syntax acceptance `(a1)` vs `0(a1)` and note the risk that only a small subset of RV64 `H` instructions is exercised here.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64m-valid.s`
Sanity test for RV64 `M` word operations: `mulw`, `divw`, `divuw`, `remw`, `remuw`. Dependencies are `llvm-mc`, `llvm-objdump`, and `+m`; it validates encoder and disassembler agreement, but risk coverage is narrow because no invalid operands, edge immediates, or alias behavior are tested.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64p-aliases-valid.s`
Alias-focused test for the experimental packed-SIMD `P` extension on RV64, comparing `-M no-aliases` output against alias-enabled output and objdump. Important symbols are alias spellings like `pmv.*`, `pneg.*`, `pabs.*`, `pmseqz.*`, `pmsnez.*`, `pwcvt*`, `pncvt*`, and `li` expansions into `pli/plui`; integration-wise it verifies assembler/disassembler canonicalization, with main risk being that semantics are not checked beyond spelling/selected constants.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64p-invalid.s`
Negative parser/validator coverage for experimental `P` on RV64. It concentrates on immediate ranges, RV32-only instruction rejection, and malformed/unsupported mnemonics like `pli.dh`; the visible FIXME shows one diagnostic is known-wrong (`invalid operand` instead of requiring RV32I), so this file documents both current constraints and an existing error-reporting gap.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64p-valid.s`
Large opcode matrix for RV64 experimental `P`, covering scalar, packed, saturating, widening, multiply-accumulate, compare/min/max, packing/unpacking, clipping, and immediate forms with exact encodings. It depends on `+experimental-p` and round-trips through objdump; integration role is broad assembler/disassembler coverage, but risk remains around maintainability because the file is exhaustive in breadth yet light on explanatory grouping and negative edge cases.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64q-invalid.s`
Small invalid-operands test for RV64 quad-precision conversions, specifically register-class mismatches between integer and FP operands on `fcvt.*.q`/`fcvt.q.*`. Its role is diagnostic stability for operand typing under `+q`; study note: no immediate or rounding-mode failures are covered here.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64q-valid.s`
Valid encoding/round-trip test for RV64-only `Q` conversion instructions `fcvt.l.q`, `fcvt.lu.q`, `fcvt.q.l`, `fcvt.q.lu`, including explicit and implicit rounding modes. It also asserts RV32 rejection under `+q`, so it ties feature enablement to `RV64I`; risk is limited breadth, since only conversion ops appear.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xqccmp-invalid.s`
Negative test for vendor extension `Xqccmp` compressed compare/push-pop forms on RV64. Important checks are operand class restrictions, `rs1 != rs2`, register-list validation, and stack-adjustment range/alignment diagnostics; it integrates the custom parser/validator layer and is valuable because many failures are syntax-structure specific rather than pure encoding failures.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xqccmp-valid.s`
Positive coverage for `+xqccmp` compressed move, pop/popret/popretz, push, and pushfp encodings with varied register-list shapes and stack deltas. It deliberately uses `--mattr=-c,+xqccmp` on objdump to isolate this extension from generic compressed decoding; risk/study note is that semantic frame layout effects are not exercised, only encoding/legal form selection.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadbs-invalid.s`
Minimal invalid test for T-Head bit-search/test extension `xtheadbs`, checking `th.tst` immediate bounds `[0, 63]` on RV64. Its integration role is just range enforcement; coverage is intentionally tiny.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadfmemidx-invalid.s`
Negative coverage for T-Head indexed floating-memory ops with `+d,+xtheadfmemidx` across both RV32 and RV64. It validates immediate range `[0,3]`, FP-vs-GPR operand classes, and disallows base/index addressing forms that do not match the custom syntax; main risk is that only a handful of malformed forms are sampled.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadfmemidx-valid.s`
Positive encoding matrix for indexed floating loads/stores `th.flr*`/`th.fsr*` and their unsigned variants under `+d,+xtheadfmemidx`. The important configuration is the small mode immediate `[0,3]`; integration-wise this anchors assembler/disassembler support for T-Head FP indexed memory on RV64.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmac-valid.s`
Straight encoding smoke test for T-Head MAC instructions `th.mula`, `th.mulah`, `th.mulaw`, `th.muls`, `th.mulsh`, `th.mulsw`. It depends only on `+xtheadmac` and round-trip disassembly; risk is no invalid coverage in this subset.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmemidx-invalid.s`
Negative test for T-Head indexed integer memory instructions, covering bad destination/source addressing forms and immediate bounds for displacement and submode fields. Integration role is parser validation for two custom syntaxes: post-indexed `(a1), imm, mode` and register-indexed `a1, a2, mode`; study note: many diagnostics are form-specific, so this file is important for front-end usability.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmemidx-valid.s`
Broad positive coverage for T-Head indexed integer memory ops: post-indexed byte/half/word/dword loads/stores and register-indexed signed/unsigned load/store variants, including unsigned “ur” forms. It exercises exact encodings across multiple element sizes and modes; main risk is no semantic relation checks between mnemonic families beyond encoding tables.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmempair-invalid.s`
Negative test for T-Head paired memory operations `th.ldd`, `th.sdd`, `th.lwud`, `th.lwd`, `th.swd`. Important constraints are offset range `[0,3]`, fixed final operand constants (`3` or `4` depending on opcode), minimum operand count, and non-overlap of `rs1/rd1/rd2`; this documents custom structural validation beyond standard MC operand parsing.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadmempair-valid.s`
Positive RV64 coverage for paired T-Head memory instructions, verifying legal combinations of offsets and required constant width selectors. Its integration role is narrow but ABI/tooling-relevant because paired loads/stores have bespoke encoding fields and overlap restrictions.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zaamo-invalid.s`
Invalid test for RV64 atomic memory ops in the `A`/`Zaamo` space. It checks the custom memory-operand parser (`(rs1)` only, zero offset only) and rejects illegal suffix spellings beyond `.aq`, `.rl`, `.aqrl`; this is mostly parser robustness rather than encoder coverage.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zaamo-valid.s`
Comprehensive valid coverage for RV64 doubleword AMOs under both `+a` and `+zaamo`, across all ordering suffixes and mnemonics `amoswap/amoadd/amoxor/amoand/amoor/amomin/amomax/amominu/amomaxu`. It also asserts RV32 rejection, so it is a key gating test for `RV64I` plus atomic subset naming.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zacas-invalid.s`
Negative test for `Zacas` compare-and-swap, focusing on zero-offset-only addressing and the even-register requirement for `amocas.q` destination/source pairs. It is useful because these constraints are architecture-specific and easy to regress in parser/register-class checks.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zacas-valid.s`
Positive coverage for `amocas.d` and `amocas.q` on RV64 with all acquire/release suffixes, plus a deliberate `CHECK-ERROR` pass showing these mnemonics must fail without `+zacas`. Important study point: the file records that odd `rd/rs2` are allowed for `.d` but not for `.q`.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zalasr-invalid.s`
Negative parser test for `Zalasr` load-acquire/store-release mnemonics. It rejects malformed suffix combinations and enforces zero offsets on memory operands; integration-wise it stabilizes mnemonic recognition rather than instruction semantics.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zalasr-valid.s`
Positive RV64-only coverage for `ld.aq`, `ld.aqrl`, `sd.rl`, and `sd.aqrl` under `+zalasr`, with a no-extension pass that checks feature gating diagnostics. The file is intentionally small and focused on new load/store suffix encodings.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zalrsc-invalid.s`
Negative LR/SC parser coverage for RV64 `lr.d`: missing parentheses and invalid extra operand on `lr.d`. It exists to pin custom operand-count and memory-form diagnostics for the LR/SC subset.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zalrsc-valid.s`
Positive test for RV64 `lr.d` and `sc.d` with all `.aq/.rl/.aqrl` suffixes under both `+a` and `+zalrsc`, plus RV32 rejection checks. Integration role is canonical encoding/feature gating for 64-bit LR/SC forms.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zba-aliases-valid.s`
Alias and `li`-materialization test for RV64 `Zba`, especially `zext.w` as `add.uw rd, rs, zero` and constant synthesis using `slli.uw`, `sh1add`, `sh2add`, `sh3add`. This is more than pure aliasing: it verifies assembler constant-lowering heuristics when `+zba` is enabled.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zba-invalid.s`
Invalid test for `Zba` word-address-generation instructions, centered on missing operands and `slli.uw` immediate range `[0,63]`. Coverage is small but locks down the special RV64-only shift-width constraint.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zba-valid.s`
Basic valid encoding test for RV64 `Zba` instructions `slli.uw`, `add.uw`, `sh1add.uw`, `sh2add.uw`, `sh3add.uw`. It is the minimal encoder companion to the richer alias/constant-lowering file.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-aliases-valid.s`
Alias test showing `ror` and `rorw` print canonically as `rori`/`roriw` when the shift count is immediate. This validates disassembler/assembler alias normalization for RV64 `Zbb`.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-invalid.s`
Negative coverage for RV64 `Zbb` word ops, checking operand count on `clzw/ctzw/cpopw/rolw/rorw/roriw` and immediate bounds for `roriw` `[0,31]` and `rori` `[0,63]`. It guards both unary/binary arity and RV64-specific rotate-immediate limits.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbb-valid.s`
Positive RV64 `Zbb` coverage for `zext.h`, `rori`, `rev8`, `clzw`, `ctzw`, `cpopw`, `rolw`, `rorw`, and `roriw`, plus notable `li` lowering cases that exploit rotates. Integration-wise this checks both instruction encoding and optimizer-like constant materialization paths exposed by the assembler.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbkb-aliases-valid.s`
Alias normalization test for RV64 `Zbkb`, again mapping `ror`/`rorw` immediate forms to `rori`/`roriw`. It overlaps with `Zbb` behavior but is scoped to the crypto bit-manip subset.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbkb-valid.s`
Valid RV64 `Zbkb` coverage for `rev8`, rotate instructions, `packw`, and the RV64-vs-RV32 encoding distinction behind `zext.h` (`packw rd, rs, zero` vs `pack`). Important study note: this file explicitly documents cross-XLEN mnemonic/encoding reuse.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbs-aliases-valid.s`
Alias and `li` lowering test for RV64 `Zbs`, mapping bit-set/clear/invert/extract with immediates to `b* i` canonical forms and showing constant synthesis through `bseti/bclri`. It is valuable for disassembler spelling and assembler immediate-folding behavior.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbs-invalid.s`
Negative parser test for `Zbs`, primarily missing operands and immediate range `[0,63]` across `bclr/bset/binv/bext` and their immediate forms. It is broad in mnemonic count but shallow in semantics.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcb-valid.s`
Compressed-bitmanip integration test proving `c.zext.w` is available only with the right extension mix: `+m,+zbb,+zba,+zcb`, and rejected on RV32. It also shows canonical compression of `add.uw s0, s0, zero`; the main dependency/risk is inter-extension coupling, which this file makes explicit.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcb-zbkb-valid.s`
Targeted compression test showing `packw s0, s0, zero` compresses to `c.zext.h` when `+zbb,+zbkb,+zcb` are enabled. Its role is to pin one cross-extension compression opportunity.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcmp-invalid.s`
Negative coverage for standard `Zcmp`, mirroring the `Xqccmp` cases but for the ratified extension names and parser. It stresses register-list grammar, required starting registers, allowed ranges, stack-adjustment legality, and malformed range syntax; this is one of the denser front-end diagnostic files in the set.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zcmp-valid.s`
Positive coverage for `Zcmp` compressed move/push/pop/popret/popretz encodings on RV64, including varied register-list lengths and stack deltas. Integration role is the standard-extension counterpart of the vendor `xqccmp` tests; risk is no semantic prologue/epilogue verification beyond encoding.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zdinx-invalid.s`
Negative test for `Zdinx`, where floating-point data lives in integer registers. It rejects true FP register loads/stores and wrong register classes on `fcvt`/`fmv` forms, documenting the distinction between `D` and `Zdinx` front-end behavior.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zdinx-valid.s`
Positive RV64 `Zdinx` conversion test for `fcvt.l.d`, `fcvt.lu.d`, `fcvt.d.l`, and `fcvt.d.lu`, all using GPRs as FP operands, with rounding modes and RV32 rejection checks. Integration-wise this is a focused register-class and XLEN gate for D-in-integer-register encoding support.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfa-only-valid.s`
Feature-isolation test for `Zfa`-only quad-register move instructions `fmvh.x.q` and `fmvp.q.x`, with a no-`Zfa` pass proving they are not implied by `+q,+zfh`. This is important extension-dependency documentation: presence of source/target FP formats is not enough without `Zfa`.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfh-invalid.s`
Negative test for half-precision `Zfh` on RV64. It covers load/store simm12 bounds and integer-vs-FP register mismatches on `fcvt.l.h`, `fcvt.lu.h`, `fcvt.h.l`, `fcvt.h.lu`; this is mainly operand validation and address-range enforcement.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfh-valid.s`
Positive RV64 `Zfh` conversion coverage with exact encodings and rounding-mode variants, plus RV32 rejection. Only conversions are present here, so the file complements rather than exhausts half-precision support.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfinx-invalid.s`
Negative test for `Zfinx`, rejecting float-register load/store syntax and wrong register classes on `fmv`/`fcvt` forms. It captures the core design of `Zfinx`: scalar FP operations reuse GPRs rather than the F register file.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zfinx-valid.s`
Positive RV64 `Zfinx` conversion coverage for single-precision forms using GPR operands/results, with explicit rounding variants and RV32 rejection. Its integration role is the `Zfinx` analogue of the regular `F` conversion tests.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zhinx-invalid.s`
Negative test for `Zhinx`, mirroring `Zfinx/Zdinx` rules for half precision: no real FP-register loads/stores and no mixed register classes on `fmv`/`fcvt`. It also documents the diagnostic text emitted when `flh` requires `Zfh/Zfhmin/Zfbfmin`.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zhinx-valid.s`
Positive RV64 `Zhinx` conversion coverage with GPR-based half-precision operands, exact encodings, rounding modes, and RV32 rejection. It serves as the direct H-integer-register counterpart to `rv64zfh-valid.s`.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zhinxmin-invalid.s`
Negative test for `Zhinxmin`, again emphasizing that FP register forms stay invalid and that `fcvt.d.h`/`fcvt.h.d` expect integer-register operands. Coverage is intentionally small and focused on register-class diagnostics.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zhinxmin-valid.s`
Positive test for mixed `+zhinx,+zdinx` conversions `fcvt.d.h` and `fcvt.h.d`, including optional rounding on the widening direction. This documents extension composition: `Zhinxmin` functionality here is exercised via visible `+zhinx,+zdinx` enablement rather than an isolated `+zhinxmin` flag.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zknd-only-valid.s`
Valid crypto test for `Zknd`-only AES decrypt/key-schedule instructions `aes64ds`, `aes64dsm`, `aes64im`, `aes64ks1i`, `aes64ks2`. It is a narrow encoder/disassembler smoke test for RV64 crypto scalar instructions.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zkne-only-invalid.s`
Negative immediate-range test for `aes64ks1i` under `+zk`, `+zkn`, and `+zkne`, asserting the legal range `[0,10]`. This is useful because the same constraint should hold across extension supersets.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zkne-only-valid.s`
Positive crypto coverage for `Zkne` encrypt/key-schedule instructions `aes64es`, `aes64esm`, `aes64ks1i`, `aes64ks2`. Integration role is direct encoding validation for the encrypt subset.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zknh-only-valid.s`
Valid test for RV64 SHA-512 helper instructions `sha512sig0`, `sha512sig1`, `sha512sum0`, `sha512sum1` under `+zknh`. It is a clean, mnemonic-to-encoding smoke suite with no extra parser complexity.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zksed-invalid.s`
Negative test for SM4 instructions `sm4ed` and `sm4ks`, pinning their small immediate range `[0,3]` under `+zks/+zksed`. Coverage is only range validation, but that is the critical custom operand here.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zmmul-invalid.s`
Negative test proving `Zmmul` does not admit division/remainder word instructions: `divw`, `divuw`, `remw`, `remuw` must still require full `M`. This is an important extension-separation file for toolchain feature gating.

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zmmul-valid.s`
Minimal positive check that `mulw` is accepted under `+zmmul`. Its role is intentionally narrow: allow multiply-only support while the paired invalid file excludes divide/remainder.

## `sources/llvm-project/llvm/test/MC/RISCV/rva-aliases-invalid.s`
Large invalid suite for atomic alias/custom-parser handling of `lr.w`, `sc.w`, and `amo*.w` using `0(reg)` syntax. It focuses on diagnostics for missing parentheses, nonzero offsets, non-registers, FP-register misuse, and missing `)`; this is strongly parser-integration oriented rather than encoding oriented.

## `sources/llvm-project/llvm/test/MC/RISCV/rva-aliases-valid.s`
Alias-roundtrip test for RV32/RV64 atomic `.w` forms with zero offsets, across all acquire/release suffixes. It documents that `0(a0)` is accepted but printed canonically as `(a0)`, and checks both assembler and objdump behavior with/without aliases.

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-aliases-valid.s`
Compressed-alias normalization test for loads/stores written as `(reg)` with omitted zero offset. It verifies canonical printed forms like `c.lw s0, 0(s1)` and `c.swsp s0, 0(sp)` on both RV32 and RV64.

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-hints-invalid.s`
Negative test for compressed hint-space rules: invalid zero/nonzero immediates, illegal use of `x0` for some forms, and RV32-only shift-limit behavior. It is mostly diagnostic coverage for the compressed parser’s special-case hint encodings.

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-hints-valid.s`
Positive hint-space coverage showing how noncanonical source forms (`c.addi x0, 7`, `c.slli64 x0`, `c.srli64 a1`) disassemble/print as canonical compressed hints. It exercises aliasing and encoding subtleties rather than ordinary semantics.

## `sources/llvm-project/llvm/test/MC/RISCV/rvc-valid.s`
Core compressed-instruction encoding suite for `C`/`Zca`, covering loads/stores, jumps/branches, arithmetic-immediate forms, moves, logic, `c.lui`, `c.unimp`, and no-extension diagnostics. It is central integration coverage for compressed assembly/disassembly across RV32 and RV64; risk is breadth over depth, since immediate exhaustiveness is explicitly left TODO.

## `sources/llvm-project/llvm/test/MC/RISCV/rvd-aliases-valid.s`
Alias suite for double-precision `D`, covering memory pseudos, sign-injection aliases (`fmv.d/fabs.d/fneg.d`), comparison aliases (`fgt.d/fge.d`), and omitted-rounding-mode forms. It also confirms ABI-name normalization of FP registers and that disassembly prefers modern aliases.

## `sources/llvm-project/llvm/test/MC/RISCV/rvd-pseudos.s`
Pseudo-expansion test for PC-relative `fld`/`fsd symbol, scratch` syntax. It shows the exact `auipc + fld/fsd %pcrel_lo(label)` sequence the assembler emits, which is ABI-relevant relocation behavior rather than instruction encoding.

## `sources/llvm-project/llvm/test/MC/RISCV/rvd-valid.s`
Broad valid `D` extension suite across RV32/RV64, including loads/stores, fused ops, arithmetic, sign/min/max, conversions, compares, classifications, and rounding modes. Important dependency note: the file explicitly checks that `D` implies `F`; it is one of the primary floating-point encoder baselines.

## `sources/llvm-project/llvm/test/MC/RISCV/rvdc-aliases-valid.s`
Compressed double-precision alias normalization for `c.fld/c.fsd/c.fldsp/c.fsdsp` with omitted zero offsets. Integration role is the compressed-FP counterpart to `rvc-aliases-valid.s`.

## `sources/llvm-project/llvm/test/MC/RISCV/rve-invalid.s`
Negative suite for RV32E/RV64E register restrictions, showing x16-x31 and related ABI names must be rejected on assembly and show as `<unknown>` when disassembled with `+e`. It also checks compressed forms that would otherwise reference disallowed registers; this is strong ABI/profile validation for the reduced-register architecture.

## `sources/llvm-project/llvm/test/MC/RISCV/rve-valid.s`
Basic acceptance test for the `E` profile, using only x0-x15 across core integer, branch, load/store, CSR, fence, and system instructions on RV32 and RV64. Its role is to prove the reduced register set still assembles correctly for the base ISA subset.

## `sources/llvm-project/llvm/test/MC/RISCV/rvf-aliases-valid.s`
Alias-rich `F` extension suite: memory pseudos, sign-injection aliases, compare aliases, CSR aliases (`frcsr/fscsr/frrm/fsrm/frflags/fsflags` and obsolete `frsr/fssr`), `fmv` spelling normalization, and omitted rounding modes. This file is important because it mixes true FP aliases with CSR-based pseudo-ops that only make sense when `F` or `Zfinx` is present.

## `sources/llvm-project/llvm/test/MC/RISCV/rvf-pseudos.s`
Pseudo-expansion test for PC-relative `flw`/`fsw` symbol forms using `auipc` plus `%pcrel_lo`. It documents relocation-aware lowering analogous to the `D` and `Q` pseudo files.

## `sources/llvm-project/llvm/test/MC/RISCV/rvf-user-csr-names.s`
CSR-name mapping test for user FP CSRs `fflags`, `frm`, and `fcsr`, checked both by symbolic name and raw uimm12. It also verifies that objdump with `+f` prefers aliases like `frflags/frrm/frcsr`, while without `F` it falls back to plain CSR syntax.

## `sources/llvm-project/llvm/test/MC/RISCV/rvf-valid.s`
Primary valid `F` extension encoding suite across RV32/RV64: loads/stores, fused ops, arithmetic, sign/min/max, conversions, `fmv`, compares, classify, and rounding modes. It is the single-precision baseline against which many later `*inx`, `D`, and `Q` tests conceptually align.

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-aliases-valid.s`
Large alias/pseudo test for base integer assembly, covering `nop/li/mv/not/neg/*z` aliases, branch pseudoinstructions, jump/jalr forms (`j/jr/ret`), CSR shortcuts, `sfence.vma` aliases, and accepted-but-canonicalized spellings. Integration role is disassembler/assembler user-facing syntax stability for the base ISA.

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-alternate-abi-names.s`
Very small ABI-name acceptance test confirming `fp` parses as alternate name for `s0` but prints back as `s0`. This is a pure naming/canonicalization check.

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-pseudos-invalid.s`
Negative test for pseudo-instruction front-end rules, especially `lga` requiring a bare symbol and store-pseudo operand form validation with `%lo/%hi`. It is useful because these failures happen before normal instruction matching.

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-pseudos.s`
Major pseudo-expansion test for integer address and TLS materialization: `lla`, `lga`, `la`, `la.tls.ie`, `la.tls.gd`, and PC-relative symbol-based loads/stores. Important configuration is PIC vs non-PIC and RV32 vs RV64 load width (`lw` vs `ld` for GOT/TLS IE); this file is highly ABI/relocation relevant.

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-valid.s`
Core integer ISA encoder/disassembler baseline spanning immediates, relocations (`%hi/%lo/%pcrel_hi/%pcrel_lo`), branches, jumps, loads/stores, ALU ops, fences, system calls, and CSR access. It is foundational integration coverage for the MC layer, with notable study value around relocation-bearing operands and symbolic CSR-number handling.

## `sources/llvm-project/llvm/test/MC/RISCV/rvih-aliases-valid.s`
Alias test for hypervisor extension `H`, showing shortened `hfence.*` forms and canonical zero-offset printing for `hlv*/hsv*` memory ops on both RV32 and RV64. It complements the encoding-focused `rvih-valid.s` and the RV64-only subset file.

## `sources/llvm-project/llvm/test/MC/RISCV/rvih-valid.s`
Valid `H` extension encoding suite for `hfence.vvma`, `hfence.gvma`, and several guest-memory load/store instructions. It runs on both RV32 and RV64 and establishes exact encodings for the base hypervisor memory-access forms.

## `sources/llvm-project/llvm/test/MC/RISCV/rvk-user-csr-name.s`
CSR-name mapping test for the crypto entropy-source CSR `seed` (`0x015`). It checks name/uimm12 assembly and aliasing to plain `csrr` in disassembly when `+zkr` is enabled.

## `sources/llvm-project/llvm/test/MC/RISCV/rvm-valid.s`
Basic valid `M` extension suite shared by RV32/RV64, covering multiply/divide/remainder families and ensuring canonical disassembly for register names. This is the non-word counterpart to the RV64-only `rv64m-valid.s`.

## `sources/llvm-project/llvm/test/MC/RISCV/rvq-aliases-valid.s`
Alias suite for quad-precision `Q`, paralleling the `F`/`D` alias files with memory pseudos, sign-injection aliases, compare aliases, and canonical register-name printing. It ensures user-facing `fmv.q/fabs.q/fneg.q` style survives assembly/disassembly.

## `sources/llvm-project/llvm/test/MC/RISCV/rvq-pseudos.s`
Pseudo-expansion test for PC-relative `flq`/`fsq` symbol forms. Like the `F` and `D` versions, it is about relocation-lowering correctness rather than opcode coverage.

## `sources/llvm-project/llvm/test/MC/RISCV/rvq-valid.s`
Broad valid `Q` extension baseline across RV32/RV64, including quad loads/stores, fused ops, arithmetic, sign/min/max, conversions to/from `S`/`D`/integers, compare/classify, and rounding modes. It explicitly notes that `Q` implies `D` and `F`, so it also checks inherited instruction availability.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv-user-csr-names.s`
CSR-name mapping test for user vector CSRs `vstart`, `vxsat`, `vxrm`, `vcsr`, `vl`, `vtype`, and `vlenb`, using both symbolic and numeric CSR encodings. It also verifies disassembly prefers simple `csrr` aliases when `+v` is active.

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/add.s`
Vector arithmetic encoding suite for `+v`, centered on add/widening-add/carry-add/saturating-add/averaging-add and widening-convert instructions across `vv/vx/vi/wv/wx` forms, masked and unmasked. Important symbols are exact encodings and the common no-`V` diagnostic; this file is broad enough to study encoding-field patterns, though it stays within one semantic family (`add`).

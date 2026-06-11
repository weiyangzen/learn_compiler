## `sources/llvm-project/llvm/test/MC/Mips/mips32r5/valid.s`
Large golden test for `llvm-mc` on `-mcpu=mips32r5`, validating parser aliases, printed mnemonics, encodings, fixups, and selected `MCInst` opcode names. It exercises a very wide slice of the ISA: FP arithmetic/compare/convert ops, branch-likely forms, coprocessor/system instructions, pseudo-lowering (`add`/`sub`/`move`/`not`/`sgt*`), and `%hi/%lo` relocation syntax on loads/stores. Its integration role is broad regression coverage for the MIPS MC layer; main risks are monolithic brittleness, line/comment sensitivity, and a few explicitly-noted printer gaps such as `.set` handling.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips1-wrong-error.s`
Negative test for `mips32r6` that documents currently wrong diagnostics rather than correct ISA behavior. It checks legacy/coprocessor instructions like `bc2f`, `bc2t`, `lwl/lwr/swl/swr`, `swre`, `lwc3`, and `swc3`, with `FileCheck` expecting either `unknown instruction` or another known-bad error class. This file is an integration guard for present diagnostic behavior; risk is that real diagnostic fixes require coordinated updates here instead of silent drift.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips1.s`
Focused rejection suite for instructions removed or gated off in `mips32r6`, run with `not llvm-mc` and checked only on stderr. It covers old alias/immediate forms (`add`, `addi`, `sub`), deprecated FP compare variants (`c.ngl.d`, `c.ngle.d`, `c.sf.*`), HI/LO register moves, and `mult/multu`; comments explicitly exclude `div/divu` because r6 re-encodes them elsewhere. Integration-wise this ensures feature checks happen before alias acceptance; the main study note is the subtle interaction between pseudo lowering and ISA gating.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips2-wrong-error.s`
Tiny wrong-diagnostic regression for `bc2tl` and `bc2fl` under `mips32r6`. It exists to pin that these are rejected as `unknown instruction` today, even if a more precise feature error would be preferable. The risk is minimal but deliberate: once diagnostics improve, this file should change or disappear.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips2.s`
Negative feature-matrix test for `mips64r6`, rejecting MIPS II-era branch-likely, HI/LO, multiply, and trap-immediate forms. The `RUN` line switches both triple and CPU to `mips64r6`, so this file validates 64-bit r6 gating rather than plain 32-bit parsing. Important note: comments again carve out `div/divu` because the r6 encoding story is special and covered in valid tests.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32-wrong-error.s`
Documents wrong current diagnostics for `bc2*` forms with and without explicit condition-code operands on `mips32r6`. Its only dependency is the `llvm-mc` stderr path and `FileCheck` line matching, but it is useful because it locks down parser behavior across operand spellings. Risk is that this is intentionally validating a bug, not correctness.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32.s`
Rejects MIPS32 instructions that are not valid in `mips32r6`, especially branch-likely FP forms, integer/floating conditional moves, and `madd/msub` integer variants. The important symbols are just the tested mnemonics; there is no code flow, only feature-error expectations. This integrates with the ISA-feature table and alias machinery; biggest risk is overlap with other negative files causing inconsistent coverage if one list changes and the others do not.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32r2.s`
Short feature-gating test for instructions associated with later/other ISA variants as seen from `mips32r6`: `lwupc` plus older four-operand FP fused multiply-add/subtract families. It verifies these are rejected with the standard “CPU feature not currently enabled” error. Study note: the filename is version-oriented, but the content is really about the r6 acceptance boundary.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips4-wrong-error.s`
Another minimal wrong-error file for `bc2tl`/`bc2fl` on `mips32r6`, framed as MIPS IV heritage. It serves the same parser-diagnostic role as the MIPS II wrong-error variant. The duplication suggests LLVM’s test suite tracks historical ISA buckets separately even when the visible symptom is identical.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips4.s`
Rejects MIPS IV features under `mips32r6`: branch-likely FP conditionals, indexed FP memory ops (`ldxc1/lwxc1/sdxc1/swxc1`), and `prefx`. This is a clean feature-gating file with no alias complexity. It helps keep the r6 instruction set from regressing toward older indexed-memory support.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips5-wrong-error.s`
Known-wrong diagnostic coverage for MIPS V-ish instructions on `mips32r6`, including `bc1any2*`, `bc1any4*`, and coprocessor-2 memory forms with out-of-range offsets. The notable detail is diagnostic precedence: these checks expect feature errors at a fixed column instead of range/operand errors. Risk is brittleness, since both message text and column numbers are locked down.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips5.s`
Very small rejection test for `luxc1` and `suxc1` under `mips32r6`. It exists to protect indexed FP load/store feature gating without the noise of a larger file. Because coverage is so narrow, any adjacent MIPS V instructions must be tested elsewhere.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid.s`
Broad malformed-operands suite for instructions that otherwise belong to `mips32r6`. It checks immediate range validation (`align`, `aui`, `break`, `cache`, `pref`, `sync`, `lsa`, coprocessor selectors), register-number validation, memory-offset width, `jalr.hb` source/destination restrictions, branch operand bans (`$zero`, identical registers), and branch target range/alignment rules; it also contains FIXME-disabled checks for unresolved predicate-hierarchy issues. Integration role is diagnostic quality rather than encoding, and the main risk is high maintenance cost due to line-sensitive stderr matching across many unrelated parser rules.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/nal.s`
Object/disassembly regression for `nal` on both little- and big-endian `mips32r6`. It uses `llvm-mc -filetype=obj` piped into `llvm-objdump` and checks that both a preceding `bnezc` and the `nal` itself have a delay-slot `nop`, with comments calling out forbidden-slot behavior. This is more integration-heavy than most MC tests because it depends on object emission and objdump formatting, not just assembly-time encoding.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/relocations.s`
Relocation and fixup test for r6 PC-relative syntax. It covers `addiupc/lapc/lwpc`, compact branches, `balc/bc`, `%pcrel_hi/%pcrel_lo`, and compact indirect jumps, checking both textual fixup kinds during assembly and final ELF relocation records via `llvm-readobj -r`. This file is ABI-relevant: regressions here would affect relocation semantics, not just parser sugar.

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/valid.s`
Primary positive test for `mips32r6`, with emphasis on unusual r6 branch encodings, new compact branches/jumps, new FP compare/select/class instructions, coprocessor-2 eqz/nez branches, and various alias canonicalizations. Important configuration includes `-show-encoding -show-inst`, stderr warning capture for deprecated `ssnop`, and comments noting operand reordering/canonicalization for `beqc/bnec/bovc/bnvc`; it also checks `%hi/%lo` relocation syntax and selected `MCInst` names. Integration role is central r6 parser/printer/encoder coverage; risk is that this very large monolithic file mixes strict correctness with accepted canonical rewrites.

## `sources/llvm-project/llvm/test/MC/Mips/mips3d/valid.s`
Minimal positive test for the `mips3d` extension enabled by `-mattr=mips3d` on `mips64r2`. It covers only four instructions (`addr.ps`, `cvt.ps.pw`, `cvt.pw.ps`, `mulr.ps`) and checks exact encodings. This is targeted extension gating; the main gap is that it provides no negative or printer-variant coverage.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips32.s`
Checks pre-MIPS32 diagnostic rules while targeting `-mcpu=mips4`: `sync 1` must reject nonzero `s-type`, and `mfc0/mtc0/mfc2/mtc2` must reject nonzero selectors. The file is about message quality, not ISA absence. It protects specialized diagnostics that differ from generic “feature not enabled” failures.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips32r2.s`
Negative test for MIPS32r2 additions (`di`, `ei`, `ext`, `ins`) when assembling for `mips4`. It is a straightforward feature-gating file with no symbols or control flow. Integration value is in ensuring later bitfield and interrupt-control instructions do not leak into older ISA targets.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips5-wrong-error.s`
Documents that many paired-single `.ps` and related instructions currently fail as `unknown instruction` on `mips4`. The list is large: arithmetic, compare, move, and fused operations across the `.ps` family. This is technical-debt tracking rather than correctness; once support or better diagnostics arrive, many expectations here will need coordinated revision.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips5.s`
Proper feature-error test for MIPS V/paired-single functionality under `mips4`, including `add.ps`, conversion helpers, `mul.ps`, `pll/plu/pul/puu`, plus `luxc1/suxc1`. It uses a `mips64` triple, so this is specifically about ISA level, not pointer width. The study note is the distinction between this file and the wrong-error variant above: same rough feature area, but different current parser outcomes.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64.s`
Mixed negative suite for `mips4` with a 64-bit triple, rejecting later instructions such as `clo/clz`, `dclo/dclz`, `deret`, `madd/msub` families, `mul`, and indexed FP memory; it also checks pre-MIPS32 selector diagnostics. The comment says this should move once MIPS5 support is available, which exposes suite organization debt. Integration-wise it captures a broad version boundary, but the file mixes several historical feature layers.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64r2-xfail.s`
Expected-failure placeholder for `rdhwr` on `mips4`, marked `XFAIL: *` and wired to XPASS if assembly ever starts failing. It exists to record a known missing rejection in LLVM MC. The risk is obvious: always-XFAIL tests are easy to forget and can hide when the underlying issue is actually fixed.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips64r2.s`
Current negative coverage for `mips4` versus many MIPS64r2-era additions: `di/ei`, `dsbh/dshd`, `mfhc1/mthc1`, `pause`, `seb/seh/wsbh`, and more, alongside selector-specific `mfc0/mtc0` errors. It complements `invalid-mips64.s` with a later feature set. Main risk is overlap and drift between similarly-scoped negative files.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/valid-xfail.s`
Catalog of paired-single compare instructions that should be valid but still fail, intentionally wrapped in an `XFAIL` harness that expects no encodings. This is not a correctness oracle yet; it is a missing-implementation inventory. Because it only asserts absence of success, it offers little localization when support changes.

## `sources/llvm-project/llvm/test/MC/Mips/mips4/valid.s`
Large positive golden file for `mips4` on a `mips64` target, covering classic MIPS IV plus 64-bit integer, memory, FP convert/round/trunc, indexed FP memory, and four-operand FP fused ops. It checks aliases, canonical printer output, many exact encodings, `%hi/%lo` relocation syntax, and selected `MCInst` names, so it spans parser, encoder, and printer layers. Like the other big valid files, the main risks are monolithic maintenance cost and mixed concern boundaries.

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips32.s`
Same pre-MIPS32 diagnostic theme as the MIPS4 counterpart, but targeted at `-mcpu=mips5`. It ensures `sync` subtype and coprocessor selector restrictions still use the specialized pre-MIPS32 messages. This is narrow but important for preserving ISA-version-specific diagnostics.

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips32r2.s`
Rejects `di`, `ei`, `ext`, and `ins` when targeting `mips5`. The file is simple feature gating with no alias complications. Its role is to keep MIPS32r2 instructions from becoming accidentally accepted on MIPS5.

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64.s`
Negative coverage for instructions later than plain MIPS5 when assembling for `mips5`, including `clo/clz`, `dclo/dclz`, `deret`, `jr.hb/jalr.hb`, `madd/msub`, and `mul`; it also checks selector-zero diagnostics. This is the version boundary between MIPS5 and later MIPS32r2/MIPS64r2-style additions. Risk is similar to the MIPS4 files: mixed historical layers in one list.

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64r2-xfail.s`
Expected-invalid-but-currently-accepted `rdhwr` test under the `mips5` directory. A visible study note is that the `RUN` line still uses `-mcpu=mips4`, which looks like a copy/paste inconsistency in the test harness. That mismatch is itself a risk because it weakens confidence in what ISA boundary the file is really exercising.

## `sources/llvm-project/llvm/test/MC/Mips/mips5/invalid-mips64r2.s`
Negative feature-gating file for MIPS64r2-style additions on `mips5`, including rotate instructions, `dsbh/dshd`, `di/ei`, `mfhc1/mthc1`, `pause`, `seb/seh/wsbh`, and the `madd/msub` integer family. It also retains selector-specific diagnostics for `mfc0/mtc0`. Integration role is broad ISA-version fencing; risk is duplication with neighboring files and many similar stderr expectations.

## `sources/llvm-project/llvm/test/MC/Mips/mips5/valid-xfail.s`
Large XFAIL inventory for MIPS5 instructions that ought to be accepted but currently are not, mostly the paired-single/PS family plus related conversions and moves. It uses a “no encoding” pattern rather than a real golden output, so it is a roadmap of missing MC support more than a correctness test. The downside is low precision when any subset starts working.

## `sources/llvm-project/llvm/test/MC/Mips/mips5/valid.s`
Primary positive test for `mips5`, structurally very similar to the MIPS4 valid file but with MIPS5-specific acceptance such as `luxc1` and `suxc1`. It covers aliases, 64-bit arithmetic/memory, indexed FP accesses, fused FP operations, exact encodings, and `%hi/%lo` relocation syntax, making it a broad parser/encoder/printer regression suite. Because of its similarity to `mips4/valid.s`, a key study note is to watch for accidental divergence or duplicated expectations that mask real ISA differences.

## `sources/llvm-project/llvm/test/MC/Mips/mips64-alu-instructions.s`
Focused syntax-and-encoding regression for documented MIPS64 arithmetic and logical forms on little-endian `mips64r2`. It checks canonicalization of alias spellings (`and`/`or`/`xor` with immediates, omitted destination shortcuts, `dsubu`-via-negative-immediate lowering), exact encodings, complex immediate expressions, and the `.set push/.set mips32r2/.set pop` wrapper around `rdhwr`. This integrates parser sugar with printer normalization; the main risk is dependence on exact pretty-print formatting and endian byte order.

## `sources/llvm-project/llvm/test/MC/Mips/mips64-expansions.s`
Extensive macro-expansion and relocation test for `mips64r2`, split across `-mattr=-xgot` and `+xgot`. It validates long-immediate materialization, `beq/bne` with immediate operands, pseudo-expansion of unaligned loads (`ulhu`, `ulw`), oversized address offsets for many load/store families, and PIC symbol accesses under GOT versus XGOT, including fixup kinds like `%got_disp`, `%got_hi`, and `%got_lo`. This file is especially ABI/tooling-relevant because it locks down exact expansion sequences and temporary-register use (`$1`/`$at`), so backend refactors here are high-churn by design.

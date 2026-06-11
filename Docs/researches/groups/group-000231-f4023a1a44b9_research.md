## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_fp16_vl.s`
- Purpose: exhaustive GAS tests for 32-bit `AVX512-FP16` + `AVX512VL` parsing/encoding on XMM/YMM forms, first in AT&T syntax, then after `.intel_syntax noprefix` in Intel syntax.
- Important symbols/configuration: only `.text`, `_start`, and the syntax-mode switch are structural; coverage is driven by comments like `MASK_ENABLING`, `ZEROCTL`, `BROADCAST_EN`, and `Disp8(7f)/(80)`.
- Visible dependencies: EVEX mask registers (`%k7`, `%k5`), XMM/YMM vector registers, 32-bit addressing modes, broadcast decorators, immediates, and many FP16 arithmetic/conversion mnemonics including compare/class/exponent/mantissa/reduction/rounding families.
- Integration role: this is a parser/encoder regression corpus for GAS i386, checking that VL FP16 instructions accept register, memory, masked, zeroing, broadcast, and displacement-boundary operands in both syntaxes.
- Risks: the file is extremely large and hand-enumerated, so omissions/duplication are easy; unusual mnemonic spellings/suffixed forms such as `...x`, `...y`, `...xx`, `...xy` make maintenance error-prone; no expected bytes are shown here, so value is concentrated in assembly acceptance and downstream compare files elsewhere.
- Study notes: read it as operand-pattern coverage, not algorithmic code. The key structure is repeated instruction families across XMM/YMM, plain/masked/zeroing, memory/broadcast, positive and negative disp8 edges, then Intel-syntax mirrors.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_vpopcntdq.s`
- Purpose: targeted tests for 32-bit full-width `AVX512_VPOPCNTDQ` `vpopcntd`/`vpopcntq` on ZMM operands.
- Important symbols/configuration: `.text`, label `vpopcnt`, and `.intel_syntax noprefix`; comments mark feature and disp8 cases.
- Visible dependencies: ZMM registers, mask/zeroing decorators, 32-bit memory operands, scalar-broadcast forms (`{1to16}`/`{1to8}` and `DWORD/QWORD BCST`), and displacement boundaries around `8128/8192` and `508/512` or `1016/1024`.
- Integration role: regression coverage for GAS acceptance of VPOPCNTDQ encodings and compressed-displacement decisions in both syntaxes.
- Risks: narrow instruction set but many near-boundary addresses, so small edits can silently drop an edge case; the Intel block adds both bare `[eax]{1toN}` and explicit `BCST` spellings, which are easy to desynchronize from AT&T coverage.
- Study notes: the main axes are element width (`d` vs `q`), mask mode, memory vs register source, and disp8 threshold validation.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_vpopcntdq_vl.s`
- Purpose: VL-sized companion tests for `AVX512VL+VPOPCNTDQ`, covering narrower vector lengths instead of ZMM-only forms.
- Important symbols/configuration: `.text`, `vpopcnt`, and Intel-syntax switch; comments explicitly call out disp8 cases.
- Visible dependencies: YMM in AT&T mode, then XMM in Intel mode; mask and zeroing decorators; broadcasts for dword/qword elements; 32-bit addressing with VL-specific disp8 edges (`4064/4096`, `2032/2048`, `508/512`, `1016/1024`).
- Integration role: ensures GAS handles VPOPCNTDQ when EVEX VL shrinks vector width, which changes valid broadcast counts and compressed displacement scaling.
- Risks: syntax blocks are not symmetric by width ordering, so reviewers need to track intended VL coverage rather than line-by-line identity; mixed YMM/XMM focus can hide missing permutations.
- Study notes: compare this file against the ZMM version to see how VL changes only operand widths, broadcast multiplicities, and disp8 thresholds.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bitalg.s`
- Purpose: tests 32-bit `AVX512BITALG` instruction acceptance for `vpshufbitqmb`, `vpopcntb/w`, plus visible `vpopcntd/q` coverage under the same feature comment.
- Important symbols/configuration: `.text`, label `bitalg`, `.intel_syntax noprefix`, and inline `Disp8` annotations.
- Visible dependencies: ZMM vectors, mask registers as destinations and writemasks, memory operands with large negative offsets, and limited broadcast forms for `vpopcntd/q`.
- Integration role: acts as a compact GAS regression set for BITALG-related encodings and mask-destination compare-style operations in both syntaxes.
- Risks: the inclusion of `vpopcntd/q` under `AVX512BITALG` comments can confuse feature ownership during maintenance; coverage is thinner than later BW/FP16 files, so missing variants may not be obvious.
- Study notes: `vpshufbitqmb` is the distinctive mask-producing instruction here; the rest mostly exercise byte/word popcount data-paths and a few dword/qword broadcast cases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bitalg_vl.s`
- Purpose: VL-width tests for `AVX512{BITALG,VL}` across XMM/YMM sizes, with both AT&T and Intel syntax.
- Important symbols/configuration: `.text`, `bitalg`, syntax switch, and feature comments combining `BITALG` with `VL`.
- Visible dependencies: XMM/YMM vector registers, mask registers, 32-bit memory addressing, masked and zeroing forms, plus broadcast forms for `vpopcntd/q` in Intel syntax (`DWORD/QWORD BCST` and `{1toN}`).
- Integration role: validates that GAS accepts BITALG instructions when VL narrows the vector size and adjusts compressed displacement scaling (`2032` for XMM, `4064` for YMM).
- Risks: the file ends with a visibly truncated final comment on the last `vpopcntq` line, which is harmless for assembly but a maintenance smell; AT&T and Intel sections cover similar intent with different explicitness.
- Study notes: `vpshufbitqmb` only appears with writemask destination `%k5{%k7}` here, while `vpopcnt*` families cover the richer masked/zeroing/broadcast space.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw-opts.s`
- Purpose: focused option-form test for AVX512BW move mnemonics, especially `.s` suffixed variants of `vmovdqu8` and `vmovdqu16`.
- Important symbols/configuration: `.text`, `_start`, and mirrored AT&T/Intel syntax blocks; only register-to-register forms appear.
- Visible dependencies: ZMM registers and optional writemask/zeroing decorators; no memory operands or immediates.
- Integration role: likely validates assembler acceptance of the `.s` mnemonic spelling alongside the base form without introducing addressing noise.
- Risks: repeated duplicate cases mean this file is easy to bloat without adding coverage; because it lacks memory/disp cases, it only protects mnemonic-option parsing, not full encoding breadth.
- Study notes: this is the narrowest file in the set. Treat it as a spelling/options regression, not an ISA-surface survey.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw-wig.s`
- Purpose: wide regression corpus for 32-bit AVX512BW “WIG” instruction forms, spanning arithmetic, packs, compares, shifts, shuffles, unpack, converts, and moves.
- Important symbols/configuration: `.text`, `_start`, and a large `.intel_syntax noprefix` mirror; comments emphasize `Disp8` boundaries and feature tags.
- Visible dependencies: ZMM vectors, XMM shift-count sources for `vpsllw/vpsraw/vpsrlw`, mask registers for writemasks and compare destinations, immediates for shuffle/align/shift instructions, and 32-bit addressing at many compressed-displacement edges.
- Integration role: high-coverage GAS acceptance test for BW opcodes whose EVEX.W handling is “WIG”, ensuring syntax, masking, memory forms, and displacement compression behave consistently.
- Risks: hand-maintained repetition across many instruction families invites drift between AT&T and Intel halves; because it is source-only, semantic mis-grouping would need separate expected-output files to catch.
- Study notes: the recurring pattern is register form, masked form, zeroing form, plain memory, large indexed memory, then positive/negative disp8 boundaries. Use one family like `vpaddb` or `vpshufb` as the template for reading the rest.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw.s`
- Purpose: the main 32-bit AVX512BW assembler coverage file, broader than `-wig`, spanning arithmetic, packs, broadcasts, compares, mask-register ops, moves, permutes, tests, and conversion stores/loads.
- Important symbols/configuration: `.text`, `_start`, `.intel_syntax noprefix`; comments annotate `AVX512BW`, some combined `AVX512{BW,VL}` aliases, mask behavior, broadcasts, and disp8 boundaries.
- Visible dependencies: ZMM/YMM/XMM vectors, k-register ALU and move instructions (`kand*`, `kmov*`, `kshift*`, `kadd*`, `kunpck*`), GPRs for `kmovd` and `vpbroadcast[b/w]`, masked vector stores, scalar/memory broadcasts, compare immediates, and dense 32-bit addressing edge cases.
- Integration role: this is a central GAS i386 regression asset for AVX512BW parsing and encoding, covering both vector instructions and related mask-register instruction subsets in one source file.
- Risks: very large manual matrix with mixed concerns; feature overlap with `avx512bw-wig.s` and `avx512bw-opts.s` means future edits can duplicate or diverge subtly; alias mnemonics like `vpcmpleb`/`vpcmpneqw` raise the chance of parser regressions if canonicalization changes.
- Study notes: split mentally into subdomains: BW vector ALU, broadcasts and narrowing stores, mask-register scalar ops, and compare/test alias mnemonics. The file is most useful as a catalog of accepted operand shapes and alias spellings.

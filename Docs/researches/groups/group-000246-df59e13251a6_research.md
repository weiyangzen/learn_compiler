## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_gfni.s`
Purpose: assembler acceptance/encoding coverage for 64-bit AVX-512 GFNI instructions that require `AVX512F` plus `GFNI`. It exercises AT&T syntax first, then Intel syntax after `.intel_syntax noprefix`.

Important symbols/configuration:
- `_start` is only a test entry label; there is no runtime logic.
- Covered mnemonics: `vgf2p8affineqb`, `vgf2p8affineinvqb`, `vgf2p8mulb`.
- Variants include plain register form, masked form `%{k7}`, zero-masking `%{k7}{z}`, memory operands, immediate operands for the affine instructions, and broadcast `{1to8}` where allowed.
- Comments like `Disp8` mark displacement-boundary cases intended to hit EVEX compressed displacement encoding.

Dependencies:
- Depends on GAS x86-64 parser/encoder understanding EVEX opmask syntax, ZMM registers, immediate operands, and Intel/AT&T syntax switching.
- Semantically tied to AVX-512/GFNI instruction tables in the assembler backend, but this file itself is pure test input.

Integration role:
- Serves as a positive testsuite source to verify that GAS accepts and encodes GFNI EVEX forms consistently across both syntaxes and across register/memory/mask/broadcast combinations.

Risks:
- Coverage is broad but selective: only ZMM-width forms are present here, so VL-width behavior is not exercised in this file.
- Boundary comments rely on exact compressed-displacement rules; if backend scaling rules change, these cases are easy to misread.
- Broadcast coverage is narrow and asymmetric across mnemonics.

Study notes:
- Compare the immediate-bearing affine forms against `vgf2p8mulb`, which has no immediate.
- Note the Intel operand order reversal relative to AT&T.
- The `[rdx+1016]{1to8}` vs `[rdx+1024]{1to8}` style boundary choices are the key encoding-stress points.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vaes.s`
Purpose: positive assembler coverage for 64-bit AVX-512 VAES instructions using full-width `zmm` operands in both AT&T and Intel syntaxes.

Important symbols/configuration:
- `_start` is the only symbol and is just a container for test cases.
- Covered mnemonics: `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`.
- Each mnemonic is tested with register-register-register form plus memory-source form, including a `Disp8`-annotated compressed displacement case.
- `.intel_syntax noprefix` switches syntax mid-file to validate parser symmetry.

Dependencies:
- Depends on GAS EVEX/AVX-512 instruction definitions for VAES, ZMM register classes, and x86-64 addressing parsing.
- No masking or broadcast syntax is exercised here; the dependency surface is narrower than in the GFNI file.

Integration role:
- Provides compact coverage for the VAES subset, mainly validating that the assembler accepts the expected operand shapes and emits encodings for both syntax families.

Risks:
- No masked `{k}` or `{z}` forms are tested, so parser/encoder regressions there would not be caught by this file.
- Only ZMM-width forms appear; VL behavior is intentionally outside scope.
- Memory coverage is minimal: one indexed address and one compressed-displacement boundary per mnemonic.

Study notes:
- This file is structurally simpler than the GFNI test: no immediates, no broadcasts, no masking.
- The repeated pattern across encrypt/decrypt and `last`/non-`last` forms makes it useful for spotting instruction-table inconsistencies.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vl-opts.s`
Purpose: syntax/encoding coverage for 64-bit `AVX512{F,VL}` move instructions, especially optional operand decorations and the `.s` mnemonic suffix forms, across XMM and YMM widths.

Important symbols/configuration:
- `_start` is a dummy label only.
- Covered mnemonics: `vmovapd`, `vmovaps`, `vmovdqa32`, `vmovdqa64`, `vmovdqu32`, `vmovdqu64`, `vmovupd`, `vmovups`.
- Every family is exercised with plain form, `.s` suffixed form, opmask `{k7}`, and zeroing `{k7}{z}`.
- Both AT&T and Intel syntaxes are covered after `.intel_syntax noprefix`.
- Despite the header saying “swap instructions,” the visible content is really about vector move forms and optional syntax decorations.

Dependencies:
- Depends on GAS support for AVX-512 VL register classes (`xmm29/xmm30`, `ymm29/ymm30`), opmask syntax, and any parser rules that distinguish the `.s` mnemonic variants from the base mnemonic.
- No memory operands appear; the dependency focus is parser acceptance and register-form encoding.

Integration role:
- Acts as a concentrated parser/encoder regression test for optional AVX-512 move syntax forms, likely guarding alternate mnemonic spellings and mask-decoration handling across both width classes.

Risks:
- The file is highly repetitive, which is good for coverage but easy to break silently if bulk-generated and not reviewed carefully.
- Because only register-to-register forms are present, it does not validate memory encodings or displacement handling for these mnemonics.
- The meaning of `.s` is not documented here; if backend behavior changes, this file alone does not explain the intended distinction.

Study notes:
- Read this as a matrix: mnemonic family × width (`xmm`/`ymm`) × suffix (`base`/`.s`) × mask state (`none`/`{k}`/`{k}{z}`) × syntax style.
- The duplicated blocks are deliberate; they are checking parser equivalence, not algorithmic behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vl-wig.s`
Purpose: positive tests for 64-bit `AVX512{F,VL}` WIG-class widening move instructions, covering sign/zero extension operations and stressing compressed-displacement boundaries for XMM/YMM destinations.

Important symbols/configuration:
- `_start` is only a test anchor.
- Covered mnemonics: `vpmovsxbd`, `vpmovsxbq`, `vpmovsxwd`, `vpmovsxwq`, `vpmovzxbd`, `vpmovzxbq`, `vpmovzxwd`, `vpmovzxwq`.
- Each instruction is tested with register source and memory source, optional `{k7}` and `{k7}{z}` masking, positive and negative displacement edges, and both XMM and YMM destination widths.
- Comments labelled `Disp8` mark cases intended to fit EVEX compressed displacement; adjacent non-`Disp8` cases sit just outside the boundary.
- Intel syntax restates the same cases with explicit memory sizes like `DWORD PTR`, `QWORD PTR`, `XMMWORD PTR`, which is important because the source element count changes with destination width.

Dependencies:
- Depends on GAS correctly resolving WIG EVEX encodings, opmask handling, destination-width-dependent memory operand sizing, and compressed-displacement scaling.
- Strongly tied to the backend’s operand-size and disp8*N rules; this file stresses those rules more than raw mnemonic diversity.

Integration role:
- Serves as a detailed boundary/regression test for widening moves, where encoding correctness depends on both element semantics and destination vector width.

Risks:
- These cases are easy to mis-maintain because the legality of `Disp8` comments depends on exact scaling factors; a small backend rule change can invalidate many expectations.
- The file only covers acceptance/encoding surfaces visible in source; it does not validate execution semantics.
- Repetition across sign/zero-extending families increases the chance of copy/paste inconsistencies, especially in explicit Intel memory sizes.

Study notes:
- The key pattern is boundary pairing: e.g. `508` vs `512`, `1016` vs `1024`, `2032` vs `2048`, plus matching negative offsets.
- Watch how source memory size changes between XMM and YMM destinations for the same mnemonic family.
- This file is the clearest example here of GAS tests being about encoding math, not just mnemonic recognition.

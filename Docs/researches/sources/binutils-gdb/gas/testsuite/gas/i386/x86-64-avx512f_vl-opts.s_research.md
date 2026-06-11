# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vl-opts.s

Source group: `group-000246-df59e13251a6`
Grouped report: `Docs/researches/groups/group-000246-df59e13251a6_research.md`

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

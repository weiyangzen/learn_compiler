# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_vpopcntdq.s

Source group: `group-000242-5b5c5e6f853f`
Grouped report: `Docs/researches/groups/group-000242-5b5c5e6f853f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_vpopcntdq.s`
- Purpose: focused 64-bit test for `AVX512_VPOPCNTDQ` instructions `vpopcntd` and `vpopcntq`.
- Important symbols/config: `_start`, `.text`, `.intel_syntax noprefix`; comments identify intended ISA feature and disp8-sensitive cases.
- Coverage focus: `zmm` register-register, masked, masked-zero, plain memory, indexed memory, and broadcast memory forms for both dword and qword population count instructions.
- Encoding cases under test: disp8 boundary probing is explicit with positive and negative edge values (`8128`/`8192`, `-8192`/`-8256` for full vectors; `508`/`512`, `1016`/`1024` for broadcasts).
- Dependencies/integration: exercises GAS EVEX handling for full-width-only VPOPCNTDQ, including broadcast scale rules that differ between `d` and `q`.
- Risks: this file is narrow by design, so it validates only `zmm` forms and not VL forms; those are split into separate BITALG/VL coverage elsewhere.
- Study notes: useful as a minimal specimen for how testsuite files encode disp8 boundary intent directly in operand values and comments.

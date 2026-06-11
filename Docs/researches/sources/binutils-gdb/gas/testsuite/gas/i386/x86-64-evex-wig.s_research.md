# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-wig.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-evex-wig.s`
Purpose: assembler test for EVEX instructions with `WIG` semantics, plus a few explicitly EVEX-forced legacy-ish extract/insert forms.

Important symbols/configuration: `.text`, `_start`, then AT&T and Intel syntax halves. It covers `vextractps`, explicit `{evex}` uses on `vpextrb/vpextrw/vpinsrb/vpinsrw`, and many sign/zero-extension moves to `zmm` destinations such as `vpmovsxbd`, `vpmovsxbq`, `vpmovsxwd`, `vpmovsxwq`, `vpmovzxbd`, `vpmovzxbq`, `vpmovzxwd`, `vpmovzxwq`. Masking and `{z}` are tested, with displacement boundary values scaled to operand width (`1016/1024`, `2032/2048`, `4064/4096` and negatives).

Dependencies: depends on EVEX masked-destination syntax, zmm register support, Intel/AT&T syntax parity, and `{evex}` / `{store}` prefix handling.

Integration role: focused EVEX WIG acceptance suite, especially for move/extend encodings and cases where EVEX must be selected explicitly.

Risks: explicit `{evex}` cases suggest ambiguity with non-EVEX encodings, so parser precedence is sensitive. As with other tests here, byte-exact expectations are not visible in this prompt.

Study notes: the scaling of disp8 limits across byte/word/dword expansion ops is the most informative part. It shows how test authors encode compressed-disp knowledge directly into source operands.

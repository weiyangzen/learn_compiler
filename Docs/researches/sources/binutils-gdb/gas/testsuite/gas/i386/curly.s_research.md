# Research: sources/binutils-gdb/gas/testsuite/gas/i386/curly.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/curly.s`
Purpose: whitespace/brace parsing test for AVX512 decorators. It checks broadcasts, rounding controls, mask/zero decorators, and `{evex}` prefixes with many spacing variants in both syntaxes. Risk is lexer fragility around curly-brace tokens and adjacent punctuation.

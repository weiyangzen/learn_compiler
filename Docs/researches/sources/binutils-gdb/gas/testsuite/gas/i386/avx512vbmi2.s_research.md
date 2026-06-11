# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi2.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi2.s`
Purpose: broad positive test for 32-bit zmm `AVX512VBMI2` instructions, including compress/expand, variable shifts, and immediate shifts. Important symbols are `vpcompress{b,w}`, `vpexpand{b,w}`, `vpshldv*`/`vpshrdv*`, and immediate `vpshld*`/`vpshrd*`; it also checks masks, zeroing, broadcasts, and disp8 thresholds. Integration role is high because it stresses multiple EVEX tuple types and operand orderings; major risk is mis-encoding immediate-vs-variable families or memory destination acceptance for compress.

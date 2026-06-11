# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw-wig.s

Source group: `group-000231-f4023a1a44b9`
Grouped report: `Docs/researches/groups/group-000231-f4023a1a44b9_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw-wig.s`
- Purpose: wide regression corpus for 32-bit AVX512BW “WIG” instruction forms, spanning arithmetic, packs, compares, shifts, shuffles, unpack, converts, and moves.
- Important symbols/configuration: `.text`, `_start`, and a large `.intel_syntax noprefix` mirror; comments emphasize `Disp8` boundaries and feature tags.
- Visible dependencies: ZMM vectors, XMM shift-count sources for `vpsllw/vpsraw/vpsrlw`, mask registers for writemasks and compare destinations, immediates for shuffle/align/shift instructions, and 32-bit addressing at many compressed-displacement edges.
- Integration role: high-coverage GAS acceptance test for BW opcodes whose EVEX.W handling is “WIG”, ensuring syntax, masking, memory forms, and displacement compression behave consistently.
- Risks: hand-maintained repetition across many instruction families invites drift between AT&T and Intel halves; because it is source-only, semantic mis-grouping would need separate expected-output files to catch.
- Study notes: the recurring pattern is register form, masked form, zeroing form, plain memory, large indexed memory, then positive/negative disp8 boundaries. Use one family like `vpaddb` or `vpshufb` as the template for reading the rest.

# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq.s

Source group: `group-000233-cbee5f22c734`
Grouped report: `Docs/researches/groups/group-000233-cbee5f22c734_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq.s`
Purpose: comprehensive positive acceptance test for 32-bit AVX512DQ instructions. It covers broadcasts, integer/floating-point conversions, extract/insert operations, floating-point classification, bitwise vector ops, range/reduce instructions, mask-register arithmetic/moves, and mask/vector transfer instructions.

Important symbols/configuration: `_start` is the top-level label. The AT&T half is followed by a very large Intel-syntax mirror. Recurrent configuration themes are `%zmm` plus some `%ymm`/`%xmm` destinations, `{%k7}` masking, `{z}` zeroing, rounding decorators like `{rn-sae}` and `{sae}`, scalar and vector broadcast forms (`{1to8}`, `{1to16}`, `qword bcst`, `dword bcst`), and numerous disp8 boundary probes (`8128/8192`, `4064/4096`, `2032/2048`, `1016/1024`, `508/512`).

Dependencies/integration role: this file is a major regression corpus for GAS i386 EVEX support, especially AVX512DQ feature gating, tuple/broadcast metadata, mask-register instruction parsing (`kandb`, `kmovb`, `kshiftlb`, `kaddb`, etc.), and syntax parity between AT&T and Intel forms.

Risks/study notes: this is extremely broad but mechanically repetitive, so parity mistakes between the two syntax sections are the main maintenance hazard. It tests legal surface area, not runtime meaning. Best study strategy is by subsystem: broadcasts/extract-insert, fp classify/range/reduce with SAE, conversion families with width-dependent broadcasts, logical vector ops with memory tuple rules, and standalone opmask instructions.

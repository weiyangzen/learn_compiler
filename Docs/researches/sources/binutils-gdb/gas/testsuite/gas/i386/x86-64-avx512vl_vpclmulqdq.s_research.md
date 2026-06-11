# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vl_vpclmulqdq.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vl_vpclmulqdq.s`
Purpose: covers `AVX512VL,VPCLMULQDQ` xmm/ymm forms, including explicit `{evex}` forcing. Important symbols are the immediate-controlled `vpclmulqdq`, alias mnemonics, disp8 boundary cases, and paired EVEX-forced duplicates that distinguish encoding choice from mnemonic legality. Integration role is verifying VL feature gating plus EVEX-vs-default encoding selection; risk/study note: especially useful for studying how GAS exposes encoding control separately from ISA enablement.

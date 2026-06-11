# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/addsubh.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/addsubh.s`
Purpose: H8/300H add/sub coverage with 16-bit and 32-bit forms enabled. Symbols/config: `.h8300h`; adds `add.l/sub.l` and `adds/subs #4,er*`. Dependencies/integration: confirms architecture-mode gating of extended register/immediate widths. Risks/study: compare directly with `addsub.s` to see what `.h8300h` unlocks.

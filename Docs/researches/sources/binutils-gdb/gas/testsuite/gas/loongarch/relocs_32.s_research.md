# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/relocs_32.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/relocs_32.s`
Purpose: 32-bit LoongArch relocation-emission matrix. Important symbols/config: branch relocations, `%abs_hi20/%abs_lo12`, `%pc_*`, `%got_*`, TLS LE/IE/LD/GD/DESC pieces, `R_LARCH_ALIGN`, `pcaddi`, `call30/tail30`, and LA32R-specific `pcadd`/`got_pcadd`/TLS `pcadd` forms. Dependencies/integration: validates relocation selection in 32-bit mode, including medium-call and descriptor relax forms. Risks/study notes: comments document intended relocation classes better than the code alone.

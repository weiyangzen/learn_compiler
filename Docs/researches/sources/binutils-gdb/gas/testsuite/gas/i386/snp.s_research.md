# Research: sources/binutils-gdb/gas/testsuite/gas/i386/snp.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/snp.s`
SEV-SNP corpus gated by `.ifdef x86_64`, covering `pvalidate`, `psmash`, `rmpupdate`, `rmpadjust`, and `rmpread` in both syntaxes; labels `att` and `intel` separate syntax blocks; role is mode-conditional operand validation for SNP instructions; risk is differing valid widths between 32-bit and 64-bit modes.

# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-satcvt.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-satcvt.s`
Purpose: saturating and truncating AVX10.2/256 conversion coverage from BF16/PH/PS/PD into integer forms. Important config/symbols: `.irp u, "", u` toggles signed/unsigned families; tests `vcvt*2ibs`, `vcvtt*2ibs`, `vcvttpd2*dqs/qqs`, `vcvttps2*dqs/qqs`, and scalar `vcvttsd2*sis`/`vcvttss2*sis`. Dependencies/integration: stresses suffix composition, mask decorators, scalar SAE, and width-dependent broadcast legality. Risks/study notes: one of the densest mnemonic-concatenation files; good for studying naming conventions, harder for pinpoint debugging.

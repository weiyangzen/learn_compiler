# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-satcvt.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-satcvt.s`
Purpose: zmm-wide saturating/truncating conversion coverage. Important config/symbols: signed/unsigned `.irp` loop, `{rn-sae}` and `{sae}` variants on selected conversion families, and mixed-width destinations like `vcvttpd2*dqs -> ymm`. Dependencies/integration: validates AVX10.2 full-width conversion tables and scalar-control modifiers. Risks/study notes: width changes inside the same mnemonic family are the main subtlety.

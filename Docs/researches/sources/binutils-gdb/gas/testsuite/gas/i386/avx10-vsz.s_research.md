# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10-vsz.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10-vsz.s`
Purpose: checks AVX10 vector-size restrictions by replaying a small mnemonic set under multiple `.arch` states. Important config/symbols: `.irp isa, default, .avx10.1/256, .avx10.1/128, .avx10.1`, `.warning "\isa"`, `.arch generic32`, then `.arch \isa`, plus both syntax modes. Dependencies/integration: validates width-gated aliases like `vcvtpd2phz`, `vcvtpd2phy`, `vcvtpd2psy`, `vfpclasspsy`, `vfpclasspsz`, and broadcast legality. Risks/study notes: semantics depend entirely on `.arch` state; this is a compact repro file for vector-size policy, not general instruction coverage.

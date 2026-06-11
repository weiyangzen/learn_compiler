# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/logicals.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/logicals.s`
Purpose: H8/300S logical coverage, extending H mode with `exr` control-register operations. Symbols/config: `.h8300s`; includes `andc/orc/xorc` against both `ccr` and `exr`. Dependencies/integration: tests extra privileged/control register namespace in S mode. Risks/study: `exr` availability is the main architecture-specific point.

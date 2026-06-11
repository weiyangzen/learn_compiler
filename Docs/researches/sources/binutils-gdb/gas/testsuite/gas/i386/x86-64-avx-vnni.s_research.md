# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni.s`
- Purpose: macro-driven positive AVX-VNNI test for `vpdpbusd`, `vpdpwssd`, `vpdpbusds`, `vpdpwssds`, plus explicit `{evex}`, `{vex}`, `{vex3}`, memory forms, high registers, and `.arch .avx_vnni`.
- Dependencies/integration: directly probes encoding-selection logic across front-end pseudo-prefixes; study note is that the file is about acceptance of multiple encodings, not just mnemonic availability.

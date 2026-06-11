# Research: sources/binutils-gdb/gas/testsuite/gas/tic54x/extaddr.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/extaddr.s`
Purpose: tests extended-addressing mode for version `548`, including `.far_mode`, `ldx`, far branches/calls, and far returns. Key configuration is `.version 548` plus `.far_mode`; symbols `F1`, `start`, and `end` anchor long-distance control-flow after a very large `.space`. Integration role is relocation/encoding coverage for far control flow; risks are page-boundary calculations, delay-slot handling, and far-address split encoding.

# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/pcr-relocs.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/pcr-relocs.s`
Purpose: positive test for `$PCR_OFFSET(from,to)` relocations using labels `S0/S1` and `L1/L2`, with both `mvk/mvkh` and `mvkl/mvkh` forms. `MVC PCE1,b0` around the sites indicates the intended PC reference anchor. Integration role is PCR relocation encoding and symbol-pair resolution; risks are correct source-location anchoring and upper/lower-half pairing.

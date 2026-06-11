# Research: sources/binutils-gdb/gas/testsuite/gas/i386/pcrel64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/pcrel64.s`
Purpose: 64-bit PC-relative relocation test covering branches, `xbegin`, RIP/EIP-relative loads, and symbolic differences with large positive addends. Important symbols/config: label `pcrel`, target label `target`, `.fill 0x8000`; integration role: checks range handling and relocation choice for 64-bit PC-relative forms; risks/study notes: the `+0x7ffff000` addends push close to range boundaries.

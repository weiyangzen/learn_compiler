# Research: sources/binutils-gdb/gas/testsuite/gas/i386/xmmword.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/xmmword.s`
Intel-syntax width-validation corpus centered on `xmmword ptr` memory operands, spanning scalar FP ops, broadcasts, conversions, insert/extract, `movq`, packed sign/zero extension, and newer FP16/QQ conversion instructions. The `xmmword` label and pervasive explicit memory widths make this a parser test for whether GAS accepts `xmmword ptr` in places where element size is smaller than 128 bits but the encoding still names a 128-bit memory source. Risk: this area is easy to regress because mnemonic semantics and spelled memory width do not always align intuitively.

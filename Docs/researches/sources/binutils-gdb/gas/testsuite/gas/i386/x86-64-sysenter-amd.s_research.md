# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sysenter-amd.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sysenter-amd.s`
Small coverage file for AMD-flavored `sysenter`, `sysexitl/sysexitq`, and Intel-syntax `sysexitd/sysexitq` spellings in 64-bit mode. No real symbols beyond section switches; integration is purely opcode acceptance and mnemonic alias handling across syntax modes. Risk is low but focused: changes in vendor-specific mnemonic tables would surface here quickly.

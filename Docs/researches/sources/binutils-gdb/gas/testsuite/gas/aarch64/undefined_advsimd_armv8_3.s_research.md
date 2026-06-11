# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/undefined_advsimd_armv8_3.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/undefined_advsimd_armv8_3.s`
Manual `.inst` regression file generating architecturally undefined AdvSIMD FCMLA/FCADD encodings via macros `gen_insns_same` and `gen_insns_elem`. It targets disassembler/validator behavior on patterns the assembler syntax cannot produce directly.

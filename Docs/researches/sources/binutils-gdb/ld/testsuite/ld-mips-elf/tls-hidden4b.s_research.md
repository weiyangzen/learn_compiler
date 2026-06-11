# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden4b.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden4b.s`
Companion to `4a`: defines the TLS `foo@` symbols and also emits 0x3000 `%got(undefb@)` loads, plus undefined data ref. Role is cross-object large-GOT + hidden TLS testcase. Risk: multi-GOT spill behavior.

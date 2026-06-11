# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/m32r-linux.inc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/m32r-linux.inc`
Purpose: Linux-flavored M32R macro backend. Important details are delayed-slot style `->` compound syntax and `trap #0` exit; study note is that startup is lighter than bare-metal `m32r.inc` because Linux provides the stack.

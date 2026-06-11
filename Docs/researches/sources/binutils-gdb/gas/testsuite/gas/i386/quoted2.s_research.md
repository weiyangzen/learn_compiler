# Research: sources/binutils-gdb/gas/testsuite/gas/i386/quoted2.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/quoted2.s`
Tests quoted string literals that look like register names in `.data`, first in AT&T syntax then after `.intel_syntax noprefix`; key symbol is `quoted`; depends on GAS string/expression parsing and guards against lexing quoted `%ebx`/`eax`/`cr0`/`k0` as registers; study note: compare syntax-mode changes only affecting bare tokens, not quoted payloads.

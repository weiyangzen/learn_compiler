# Research: sources/binutils-gdb/gas/testsuite/gas/i386/reloc64.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/reloc64.s`
64-bit counterpart to `reloc32.s`, adding `movabs`, RIP-relative/EIP-relative forms, `@gotpcrel`, TLS relocs, `@gotplt`, gather-address corner cases, and mixed-size data directives; key macros remain `bad`/`ill`; role is x86-64 relocation coverage across absolute, PC-relative, GOT, TLS, and addend cases; risk is sign/zero extension and width-specific relocation rules.

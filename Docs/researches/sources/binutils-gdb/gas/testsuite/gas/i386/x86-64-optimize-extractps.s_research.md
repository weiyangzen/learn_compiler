# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-extractps.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-extractps.s`
Purpose: optimization/canonicalization coverage for `extractps`/`vextractps`. Important items: register vs memory destinations, extended registers `%r18d/%r18`, and XMM17 source in VEX form. Integration role: encoding choice with high register numbers and immediate zero. Risks/study notes: good for studying how legacy and VEX forms diverge when extended regs force different prefixes.

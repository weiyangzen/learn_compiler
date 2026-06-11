# Research: sources/binutils-gdb/gas/testsuite/gas/i386/mpx.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/mpx.s`
Purpose: positive MPX instruction corpus including bounds register moves/checks, indexed load/store forms, and `bnd`-prefixed control transfers in both syntaxes. Important symbols/config: `start`, `foo`, `bad`, `.insn` lines for malformed cases, many `%bnd*` registers; integration role: canonical MPX parser/encoder regression file; risks/study notes: the final `bad` block shows that even in a “positive” file, some raw-encoding negative probes are embedded.

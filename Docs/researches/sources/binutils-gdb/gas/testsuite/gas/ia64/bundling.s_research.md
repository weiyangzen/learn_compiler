# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/bundling.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/bundling.s`
Checks explicit IA-64 bundling and procedure directives: `.explicit`, `.proc/_start`, `.prologue`, `.body`, bundle templates `{.mii}` and `{.mfb}`, stops, and a saved `ar.lc`. It integrates with bundle formation, procedure metadata emission, and stop placement. Risk is that bundle-template rules are fragile, so formatting or nop insertion changes can affect expected output.

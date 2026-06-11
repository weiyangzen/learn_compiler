# Research: sources/binutils-gdb/gprofng/src/gp-gmon.h

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-gmon.h`
Small glue header for the gmon-conversion tool. It includes `corefile.h`, defines `DBG` as a no-op unless `DEBUG` is set, aliases `done(INT)` to `exit(INT)`, and provides fallback `MIN`/`MAX`. Its integration role is convenience and shared conventions across the gmon reader/converter sources; the main note is that `done()` hard-exits, so lower layers are not written for recovery.

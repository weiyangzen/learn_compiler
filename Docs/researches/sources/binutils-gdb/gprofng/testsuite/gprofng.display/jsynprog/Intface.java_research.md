# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Intface.java

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Intface.java`
- Purpose: tiny Java interface used by the synthetic Java workload.
- Important symbols/config: declares `add_int(int)` and `add_double(int)`.
- Dependencies: implemented by `Routine`.
- Integration role: likely ensures interface dispatch paths appear in profiles, not just direct concrete-class calls.
- Risks: none in isolation.
- Study notes: useful for testing Java method attribution across interface calls.

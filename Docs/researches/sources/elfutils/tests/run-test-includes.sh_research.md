# Research: sources/elfutils/tests/run-test-includes.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-test-includes.sh`
Purpose: compile-smoke test that each public header can be included standalone with only the expected include paths. Important configuration is direct `${CC} -c -o /dev/null -xc -` invocations for `libelf.h`, `gelf.h`, `dwarf.h`, `libdw.h`, `libdwfl.h`, `libdwelf.h`, and `libasm.h`. Integration role is API packaging hygiene; risk is that it checks inclusion only, not linkability or semantic compatibility.

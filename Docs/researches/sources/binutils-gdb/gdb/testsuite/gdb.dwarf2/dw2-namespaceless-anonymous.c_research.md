# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-namespaceless-anonymous.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-namespaceless-anonymous.c`
This source defines a single symbol `_ZN12_GLOBAL__N_11vE = 1`, which is a mangled anonymous-namespace-style name, plus trivial `main`. Purpose is to test name demangling or namespace reconstruction when no explicit namespace DIE may be present. Integration role is symbol-table side rather than DWARF-rich source behavior. Study note: the mangled global itself is the test vector.

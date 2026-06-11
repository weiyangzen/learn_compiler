# Research: sources/bpftrace/tests/testprogs/uprobe_nofp.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/uprobe_nofp.c`
Purpose: stack-unwinding fixture compiled without frame pointers. Important symbols: call chain `funcA`→`funcB`→`funcC`→`funcD`, global `sink`, infinite loop. Integration role: validates DWARF-based unwinding when frame pointers are absent.

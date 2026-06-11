# Research: sources/bpf-next/scripts/kconfig/qconf.h

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/qconf.h`
Purpose: declarations for the Qt Kconfig frontend classes and enums. Key contents: view-mode enums (`singleMode`, `menuMode`, `symbolMode`, `fullMode`, `listMode`), option-mode enum, widget subclasses, signals/slots contracts, and static actions/lists. Dependencies: Qt widget headers plus `expr.h` for Kconfig types. Integration role: class ABI between `qconf.cc` translation units and moc-generated Qt code. Risks/study notes: many methods mutate shared static state (`allLists`, action pointers); understanding signal flow is essential before modifying UI behavior.

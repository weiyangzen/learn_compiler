# Research: sources/bpf-next/lib/plist.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/plist.c`
Purpose: implementation of a descending-priority sorted intrusive list with separate node-order and priority-run links.
Important symbols: `plist_add`, `plist_del`, and `plist_requeue` are the exported manipulation primitives; under `CONFIG_DEBUG_PLIST`, internal consistency checkers validate prev/next links and a built-in self-test stress-loads random operations.
Dependencies: `linux/plist.h`, standard list primitives, optional scheduler/ktime/module code for debug self-test.
Integration role: shared priority-list primitive used by scheduler/locking-style code that needs ordered priorities with FIFO-ish handling among equals.
Risks: misuse of empty/non-empty node state triggers warnings/BUGs in debug paths; `plist_requeue()` assumes the node is already in the list.
Study notes: the data structure keeps `node_list` globally ordered while `prio_list` links only the first node of each equal-priority run, which is why add/delete logic is more intricate than a plain sorted list.

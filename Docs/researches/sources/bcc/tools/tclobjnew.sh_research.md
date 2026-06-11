# Research: sources/bcc/tools/tclobjnew.sh

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tclobjnew.sh`
- Purpose: shell wrapper invoking `lib/uobjnew.py` with Tcl mode.
- Important symbols/config: identical wrapper structure to the other Tcl shims.
- Dependencies: external `lib/uobjnew.py`.
- Integration role: command-name compatibility layer for Tcl object-allocation/new-object tracing.
- Risks/study notes: no independent logic to study beyond argument forwarding.

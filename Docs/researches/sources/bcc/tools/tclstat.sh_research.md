# Research: sources/bcc/tools/tclstat.sh

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tclstat.sh`
- Purpose: shell wrapper invoking `lib/ustat.py` with Tcl mode.
- Important symbols/config: identical `lib` path construction and passthrough args.
- Dependencies: external `lib/ustat.py`.
- Integration role: Tcl-specific statistics wrapper.
- Risks/study notes: wrapper assumes relative layout under `tools/lib`.

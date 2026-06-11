# Research: sources/bpf-next/scripts/headerdep.pl

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/headerdep.pl`
- Purpose: detects cycles in header `#include <...>` graphs or emits the graph in GraphViz format.
- Important symbols: `parse_all()` builds the dependency map with line numbers, `detect_cycles()` searches for recursive inclusion chains, `print_cycle()` formats GCC-like warnings, and `graph()` emits DOT edges.
- Dependencies/config: supports `-I` include dirs, `--all`, and `--graph`. Searches headers by walking the configured include roots.
- Integration role: developer diagnostic helper for header hygiene.
- Risks/study notes: only angle-bracket includes are parsed; quoted includes and preprocessor conditionals are ignored. The tool is therefore a structural approximation, not a full preprocessor simulation.

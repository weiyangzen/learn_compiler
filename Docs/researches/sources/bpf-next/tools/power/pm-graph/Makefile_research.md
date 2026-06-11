# Research: sources/bpf-next/tools/power/pm-graph/Makefile

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/Makefile`
Installation-only Makefile for pm-graph. It installs Python scripts, config files, man pages, and symlinked entrypoints under `$(LIBDIR)/pm-graph` and `$(BINDIR)`. Integration role is packaging/distribution rather than compilation; `all` intentionally does nothing. Risks: uninstall recursively removes installed contents by glob and assumes exclusive ownership of those directories, and symlink targets are relative filesystem paths.

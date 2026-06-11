# Research: sources/bpf-next/scripts/dtc/Makefile

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/Makefile`
- Purpose: host-build rules for the device tree compiler tools in `scripts/dtc`.
- Important symbols/config: `hostprogs-always-*` builds `dtc` and `fdtoverlay`; `dtc-objs` lists compiler sources plus generated lexer/parser objects; `libfdt-objs` are linked directly into `fdtoverlay` instead of a separate library.
- Dependencies/integration: adds `$(src)/libfdt` include path and defines `NO_YAML`; generated lexer/parser objects get extra include path `-I $(src)`; explicit dependency ensures lexer waits for parser header.
- Risks: `.gitignore` must be kept in sync manually; vendoring libfdt objects directly into a hostprog couples build behavior tightly to this makefile layout.
- Study notes: `NO_YAML` means the in-kernel dtc host build omits YAML output support present upstream.

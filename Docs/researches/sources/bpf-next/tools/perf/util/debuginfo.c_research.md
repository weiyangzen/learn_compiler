# Research: sources/bpf-next/tools/perf/util/debuginfo.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/debuginfo.c`
- Purpose: opens DWARF debuginfo for binaries/modules and optionally fetches sources via debuginfod.
- Important symbols/config:
  - `offline_callbacks` configures libdwfl for offline lookup using standard debuginfo search plus build-id ELF lookup.
  - `debuginfo__init_offline_dwarf()` opens a file, creates a `Dwfl`, reports it offline, fetches DWARF, and records build ID/bias.
  - `debuginfo__new()` first tries distro/build-id style debuginfo paths derived from a `dso`, then falls back to the binary itself.
  - `debuginfo__get_text_offset()` locates `.text` via relocation info, mainly for modules.
  - `get_source_from_debuginfod()` is feature-gated and uses elfutils debuginfod client APIs.
- Dependencies:
  - libdw/libdwfl types and functions.
  - perf `dso`, `build-id`, `symbol`, and debug logging helpers.
- Integration role: reusable DWARF acquisition layer for other symbol/probe/source-resolution features.
- Risks:
  - Error paths must balance `dwfl_end()` vs raw `close(fd)`.
  - Fallback behavior means callers may silently get DWARF from the main binary rather than separate debuginfo.
- Study notes:
  - The `distro_dwarf_types` search order is explicit and encodes packaging conventions perf knows about.

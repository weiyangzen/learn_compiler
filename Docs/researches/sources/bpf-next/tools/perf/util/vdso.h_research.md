# Research: sources/bpf-next/tools/perf/util/vdso.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/perf/util/vdso.h`
Purpose: tiny perf utility header for recognizing and managing VDSO DSOs/maps.

Important symbols/configuration: `VDSO__MAP_NAME`, `DSO__NAME_VDSO*` define canonical names; `is_vdso_map()` is a strict string match against `"[vdso]"`; forward declarations expose `dso__is_vdso()`, `machine__findnew_vdso()`, and `machine__exit_vdso()`.

Dependencies: `linux/types.h`, `string.h`, `stdbool.h`, plus opaque `struct dso`, `machine`, `thread`.

Integration role: lets perf’s symbol/machine code special-case VDSO mappings without pulling larger headers into every caller.

Risks/study notes: `is_vdso_map()` only matches the exact map name, not `vdso32`/`vdsox32`; those variants are handled elsewhere via DSO naming helpers, so callers must choose the right predicate.

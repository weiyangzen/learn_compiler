# Research: sources/bpf-next/tools/perf/perf-read-vdso.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/perf-read-vdso.c`
Purpose: standalone helper that dumps the current process VDSO image to stdout.

Important symbols/configuration:
- `VDSO__MAP_NAME` is fixed to `"[vdso]"`.
- Includes `util/find-map.c` directly to reuse `find_map()` implementation.
- Reads the `[vdso]` mapping range and writes raw bytes to stdout.

Dependencies:
- `find_map()` implementation from perf util tree.
- Standard stdio/string APIs.

Integration role:
- Utility binary/tooling helper for VDSO capture or tests.

Risks:
- Direct inclusion of a `.c` file couples this helper tightly to `find-map.c`.
- No metadata output; consumers must know they are reading a raw ELF image.

Study notes:
- Small example of mapping-based `/proc/self/maps` style extraction.

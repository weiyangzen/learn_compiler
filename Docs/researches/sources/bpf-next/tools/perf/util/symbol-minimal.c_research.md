# Research: sources/bpf-next/tools/perf/util/symbol-minimal.c

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/symbol-minimal.c`
- Purpose: reduced symbol/build-id implementation for builds without full libelf support.
- Important symbols/config: minimal `filename__read_build_id()`, `sysfs__read_build_id()`, lightweight `symsrc__init()/destroy()`, `dso__type_fd()`, and many stubbed APIs returning failure/no-op.
- Dependencies: raw ELF header/program-header parsing via `<elf.h>`, endian helpers, file/stat I/O, and the shared `dso`/`symsrc` interfaces.
- Integration role: compatibility backend that can still identify ELF class and extract GNU build-id from PT_NOTE segments, but does not load real symbol tables or maps.
- Risks: intentionally incomplete; `filename__read_debuglink()`, `file__read_maps()`, `kcore_*`, and `filename__has_section()` are unsupported; visible bug in 32-bit swapped PT_NOTE parsing sets `p_filesz` from `p_offset` instead of `p_filesz`, which can break build-id extraction on endian-swapped ELF32.
- Study notes: useful contrast with `symbol-elf.c` because it shows the minimum perf needs to keep DSOs identifiable even without symbol loading.

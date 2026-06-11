# Research: sources/bpf-next/tools/perf/util/build-id.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/build-id.h`
- Purpose: public declarations and constants for build-id handling.
- Important symbols/config: sizes (`BUILD_ID_SIZE`, `SBUILD_ID_SIZE`, etc.), `struct build_id`, cache/session APIs, `buildid_dir`.
- Dependencies/integration: shared by many perf subsystems needing build-id caching or build-id table writing.
- Risks: callers must respect ownership of returned heap strings and output buffer sizing.
- Study notes: `build_id_cache__add_s()` inline wrapper just forwards optional-name/root-dir as null.

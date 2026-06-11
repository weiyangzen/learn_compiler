# Research: sources/bpf-next/tools/perf/util/debuginfo.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/debuginfo.h`
- Purpose: compile-time abstraction for debuginfo support.
- Important symbols/config:
  - Full `struct debuginfo` and real APIs when `HAVE_LIBDW_SUPPORT` is enabled.
  - Stubbed `debuginfo__new/delete/get_text_offset` otherwise.
  - Similar feature-gated wrapper for `get_source_from_debuginfod()`.
- Dependencies: `dwarf-aux.h` only in the libdw-enabled path.
- Integration role: lets callers compile regardless of DWARF/debuginfod availability.
- Risks:
  - Stub behavior returns `NULL`/`-EINVAL`/`-ENOTSUP`; callers must treat lack of support distinctly from runtime failure if they care.
- Study notes:
  - `typedef void Dwarf_Addr;` in the stub path is a compatibility trick so signatures still parse.

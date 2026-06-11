# Research: sources/bpf-next/tools/perf/trace/beauty/pkey_alloc.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/pkey_alloc.c`
Defines the generic `strarray__scnprintf_flags()` helper used by many beauty modules and then applies it to `pkey_alloc` access-right bits via a generated `PKEY_*` array. The helper’s contract is “index 0 means zero/no flags, higher indices map to bit position+1”; a visible risk is the fallback format string `scnprintf(..., "0x%#", bit)`, which looks malformed and worth auditing.

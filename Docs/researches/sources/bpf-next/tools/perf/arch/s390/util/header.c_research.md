# Research: sources/bpf-next/tools/perf/arch/s390/util/header.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/s390/util/header.c`
**Purpose:** Builds an s390 CPU ID string from `/proc/sysinfo` and optionally `/proc/service_levels`. **Key symbols/config:** `get_cpuid()` extracts `Manufacturer`, `Type`, `Model`, and optionally CPU-MF `version` and `authorization`, returning comma-separated output; `get_cpuid_str()` allocates a 128-byte buffer and reuses `get_cpuid()`. **Dependencies/integration:** used by perf header CPU identification. **Risks/study notes:** parser is line-format sensitive but intentionally tolerant of missing `/proc/service_levels`; it returns `ENOBUFS` when the final `snprintf` length exceeds the caller buffer.

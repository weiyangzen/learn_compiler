# Research: sources/bpf-next/tools/perf/arch/loongarch/util/header.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/loongarch/util/header.c`
**Purpose:** Implements CPU ID extraction for LoongArch by parsing `/proc/cpuinfo`. **Key symbols/config:** `_get_field()` returns the last space-delimited token before newline; `_get_cpuid()` looks for `Model Name`; public APIs are `get_cpuid()` and `get_cpuid_str()`. **Dependencies/integration:** plugs into perf header/cpu identity reporting. **Risks/study notes:** parser is format-sensitive and only keeps the last token on the matched line; `get_cpuid()` checks `sz < strlen(cpuid)` instead of leaving room for NUL, so exact-fit buffers still truncate.

# Research: sources/bpf-next/tools/perf/arch/riscv/util/header.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/riscv/util/header.c`
**Purpose:** Implements RISC-V CPU ID parsing from `/proc/cpuinfo`. **Key symbols/config:** `_get_cpuid()` collects `mvendorid`, `marchid`, and `mimpid`, then formats `mvendorid-marchid-mimpid`; public entrypoints are `get_cpuid()` and `get_cpuid_str()`. **Dependencies/integration:** plugs into perf header CPU identification. **Risks/study notes:** `get_cpuid()` dereferences `cpuid` with `strlen(cpuid)` without first checking for NULL; the size check also appears off-by-one for the trailing NUL.

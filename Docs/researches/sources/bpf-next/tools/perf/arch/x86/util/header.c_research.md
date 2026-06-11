# Research: sources/bpf-next/tools/perf/arch/x86/util/header.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/header.c`
- Purpose: x86 CPUID string construction and CPUID-pattern matching utilities for perf headers and PMU mapping.
- Important symbols: `get_cpuid_0()` builds the 12-byte vendor string from CPUID leaf 0. `__get_cpuid()` formats `vendor,family,model,step` or `vendor-family-model-step` strings after decoding leaf 1 family/model extensions. `get_cpuid()`, `get_cpuid_str()`, `is_full_cpuid()`, and `strcmp_cpuid_str()` are the public helpers.
- Core details: family/model normalization follows x86 extended family/model rules. `__get_cpuid()` uses a `$` terminator in the format string to detect truncation and returns `ENOBUFS` if the buffer was too small.
- Matching behavior: `strcmp_cpuid_str()` treats `mapcpuid` as a regex, optionally ignores stepping when the mapping string is not in full `vendor-family-model-stepping` form, and requires full IDs when the map string is full.
- Dependencies: `cpuid.h` low-level helper, libc regex APIs, and perf logging.
- Integration role: feeds vendor gating (`auxtrace.c`), PMU/platform matching, and user-visible CPUID identification strings.
- Risks: regex-based matching is flexible but easy to misuse with invalid expressions. The truncation sentinel approach is simple but unusual; callers must respect the return code.
- Study notes: the distinction between “full CPUID” and prefix-style matching matters. This file is about platform identity formatting and matching, not feature-bit decoding.

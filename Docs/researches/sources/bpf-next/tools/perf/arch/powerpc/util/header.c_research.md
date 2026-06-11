# Research: sources/bpf-next/tools/perf/arch/powerpc/util/header.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/powerpc/util/header.c`
**Purpose:** PowerPC CPU ID and metric runtime-parameter helpers. **Key symbols/config:** `is_compat_mode()` compares `AT_PLATFORM` vs `AT_BASE_PLATFORM`; `get_cpuid()` returns `"ver,rev"` from PVR using `mfspr(SPRN_PVR)`; `get_cpuid_str()` returns actual PVR or `0x00ffffff` in compatibility mode so JSON event selection falls back to `pmu-events/.../compat`; `arch_get_runtimeparam()` reads `/devices/hv_24x7/interface/{sockets|coresperchip}` based on metric aggregation mode. **Dependencies/integration:** uses `utils_header.h`, auxv, sysfs helpers, and metricgroup metadata. **Risks/study notes:** compat-mode policy is a deliberate abstraction, not raw hardware identity; string-based auxv comparison assumes both auxv values are valid strings.

# Research: sources/bpf-next/arch/powerpc/perf/hv-common.h

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/hv-common.h`
- Purpose: shared declarations/macros for hypervisor-backed perf PMUs.
- Important symbols/config: `struct hv_perf_caps`; `EVENT_DEFINE_RANGE_FORMAT` and `EVENT_DEFINE_RANGE` generate both sysfs `format` attributes and accessors like `event_get_<field>()`.
- Dependencies: uses perf attr layout conventions and is included by both `hv-24x7.c` and `hv-gpci.c`.
- Integration role: removes duplicated bitfield boilerplate for perf raw event encoding.
- Risks: generated accessors assume fields fit in `u64` and rely on `BUILD_BUG_ON` for bit-range sanity only.
- Study notes: `EVENT_DEFINE_RANGE_FORMAT_LITE` is for aliases that need sysfs exposure without accessor functions.

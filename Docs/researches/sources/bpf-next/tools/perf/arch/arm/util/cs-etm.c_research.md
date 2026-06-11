# Research: sources/bpf-next/tools/perf/arch/arm/util/cs-etm.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/util/cs-etm.c`
- Purpose: CoreSight ETM/ETMv4/ETE recording backend for perf on ARM.
- Important symbols/config: version detection (`cs_etm_get_version()`), option validation (`cs_etm_validate_*`), recording setup (`cs_etm_recording_options()`), metadata synthesis/fill (`cs_etm_info_fill()` and helpers), snapshot lifecycle, `cs_etm_record_init()`, default attr config.
- Dependencies: perf auxtrace/event/session/PMU infrastructure, sysfs metadata files, CoreSight PMU constants, page-size helpers.
- Integration role: configures ETM events, validates requested timestamp/contextid support per CPU, manages AUX buffers, and emits session metadata consumed by decoders.
- Risks/study notes: many paths rely on sysfs file presence/content; CPU-map intersection logic is careful but complex; metadata format encodes tracer version per CPU, so decoder compatibility depends on these layout constants staying aligned.

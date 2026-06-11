# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_benchmark.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_benchmark.h`
Purpose: declaration header for the benchmark/debug printer entrypoint. It exports only `lsdc_show_benchmark_copy()`, so its role is to let debugfs code call into the benchmark unit. Study note: no hardware state lives here.

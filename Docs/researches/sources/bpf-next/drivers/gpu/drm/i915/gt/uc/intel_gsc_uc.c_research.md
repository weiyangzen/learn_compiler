# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.c

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.c`
- Purpose/integration: Top-level lifecycle manager for the GSC microcontroller: early init, full init, workqueue-driven load/proxy handling, resume-triggered deferred load, status printing, and resource teardown.
- Key symbols/deps/risks: `gsc_work()` serializes `GSC_ACTION_FW_LOAD` and `GSC_ACTION_SW_PROXY`, `gsc_allocate_and_map_vma()` reserves stolen memory for firmware use, and `intel_gsc_uc_load_start()` queues async load. Important integration points are pinned GSCCS context creation, best-effort proxy init (return value ignored), HuC auth sequencing, and status transitions; the code is intentionally asynchronous and sensitive to PM/IRQ ordering.

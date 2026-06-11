# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_engine_cs.h

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_engine_cs.h`
Purpose: declarations for gen6/gen7/HSW engine command-streamer functions.
Key symbols: prototypes for flush, breadcrumb, batch-start, and IRQ helpers; includes `intel_gpu_commands.h`.
Dependencies/integration: interface used when wiring engine ops for these generations.
Risks/study notes: no implementation, but it shows the gen6/gen7 split between RCS and XCS/VCS paths.

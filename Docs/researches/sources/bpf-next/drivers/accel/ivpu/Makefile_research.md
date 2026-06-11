# Research: sources/bpf-next/drivers/accel/ivpu/Makefile

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/Makefile`
- Purpose: object composition for the `intel_vpu` module.
- Important symbols/configuration: lists core objects, optional `ivpu_debugfs.o` and `ivpu_coredump.o`, `obj-$(CONFIG_DRM_ACCEL_IVPU) += intel_vpu.o`, `subdir-ccflags-$(CONFIG_DRM_ACCEL_IVPU_DEBUG) += -DDEBUG`, and a per-file include override for `ivpu_trace_points.o`.
- Dependencies/integration: mirrors Kconfig feature switches into concrete module contents.
- Risks/study notes: object list is the authoritative integration map for this subset; feature-gated files must keep stub headers in sync with these conditionals.

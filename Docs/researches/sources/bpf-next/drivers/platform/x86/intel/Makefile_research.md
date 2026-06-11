# Research: sources/bpf-next/drivers/platform/x86/intel/Makefile

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/Makefile`
- Purpose: build glue for Intel platform drivers and Intel subdirectories.
- Important symbols: `obj-$(CONFIG_...) += subdir/` for grouped subsystems; `intel-target-*` lists per-driver objects; `INTEL_OBJ_TARGET` macro prefixes single-object modules as `intel-<name>.o`.
- Integration role: maps Kconfig symbols to produced module names like `intel_hid`, `intel_vbtn`, `intel_vsec_tpmi`.
- Risks/study notes: the generated prefixing means source file names and module names differ; reading Kconfig help text alongside this Makefile is necessary to track resulting module artifacts.

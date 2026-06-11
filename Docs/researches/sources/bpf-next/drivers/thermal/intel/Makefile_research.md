# Research: sources/bpf-next/drivers/thermal/intel/Makefile

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/Makefile`
- Purpose: build map for Intel thermal objects and subdirectories.
- Key symbols/config: direct object-to-Kconfig wiring, plus `obj-$(CONFIG_INT340X_THERMAL) += int340x_thermal/`.
- Dependencies/integration: `therm_throt.o` is tied to `X86_THERMAL_VECTOR`; `intel_hfi.o` is separate from the broader INT340x stack.
- Risks/study notes: useful as the quickest index of which features live in this subtree and which are built as standalone objects versus subdir aggregates.

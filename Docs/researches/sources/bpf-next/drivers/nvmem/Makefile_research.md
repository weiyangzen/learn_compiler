# Research: sources/bpf-next/drivers/nvmem/Makefile

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/Makefile`
Purpose: kbuild manifest for the NVMEM core, layout bus, and all concrete NVMEM provider objects.

Important symbols/configuration: `obj-$(CONFIG_NVMEM) += nvmem_core.o` builds `core.o`; `obj-$(CONFIG_NVMEM_LAYOUTS) += nvmem_layouts.o` builds `layouts.o`; per-driver `obj-$(CONFIG_...)` lines map Kconfig symbols to object names.

Dependencies/integration: tightly paired with `Kconfig`; also delegates layout subdirectory build with `obj-y += layouts/`.

Risks/study notes: some module/object names differ from source filenames (`apple_nvmem_spmi.o`, `nvmem_qcom-spmi-sdam.o`), which matters when tracing module names or linking expectations.

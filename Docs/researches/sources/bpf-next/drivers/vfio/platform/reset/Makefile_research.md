# Research: sources/bpf-next/drivers/vfio/platform/reset/Makefile

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/reset/Makefile`
Purpose: build rules for platform reset helper modules. Each config produces a small standalone module registering a reset callback by compatible string, with naming split between dashed module names and underlying `.o` files. Integration note: these modules are loaded on demand via the `vfio-reset:<compat>` alias path defined in the common private header macros.

# Research: sources/bpf-next/drivers/gpu/drm/gma500/opregion.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/opregion.c`
- Purpose: ACPI OpRegion support for Intel graphics firmware interaction, especially ASLE backlight events and ACPI mailbox readiness.
- Key symbols/config: defines OpRegion mailbox layouts (`opregion_header`, `opregion_acpi`, `opregion_asle`) and setup offsets; `psb_intel_opregion_setup()` maps the OpRegion from PCI config `ASLS`; `psb_intel_opregion_init()` enables ACPI readiness and notifier registration; `psb_intel_opregion_asle_work()` handles ASLE backlight requests via `gma_backlight_set()`.
- Dependencies/integration/risks: depends on ACPI, workqueues, PCI config, and pipe event enabling from IRQ code; core load/unload calls setup/init/fini, and ASLE interrupts schedule deferred work. Visible risk: several ASLE macro blocks are duplicated verbatim; functionality is partial, with only backlight handling implemented.

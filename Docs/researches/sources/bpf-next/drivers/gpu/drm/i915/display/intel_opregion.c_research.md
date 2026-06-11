# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_opregion.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_opregion.c`
- Purpose: ACPI OpRegion implementation for BIOS/firmware mailbox communication, VBT/EDID retrieval, ACPI event integration, backlight ASLE handling, and SWSCI notifications.
- Important symbols/config: packed mailbox structs (`opregion_header`, `opregion_acpi`, `opregion_swsci`, `opregion_asle`, `opregion_asle_ext`), mailbox bits (`MBOX_*`), SWSCI function encodings, `intel_opregion_setup()`, `intel_opregion_notify_encoder()`, `intel_opregion_get_vbt()`, `intel_opregion_get_edid()`, suspend/resume/register hooks.
- Dependencies: ACPI notifier/video, PCI config space (`ASLS`, `SWSCI`), DMI quirks, memremap/memunmap, backlight helpers, EDID validation/allocation, BIOS/VBT validation, workqueues for ASLE interrupts.
- Integration role: firmware-facing side channel for display hotkeys/power/backlight/panel metadata. It seeds VBT fallback data, exposes debugfs dump, and informs BIOS of adapter/encoder power transitions.
- Risks: firmware ABI is fragile and platform-specific; several paths trust BIOS-provided timeouts/bitmaps but clamp them defensively; SWSCI port numbering is explicitly “bizarre”; mailbox callbacks are partially unsupported and return failure bits; DMI quirks decide whether to trust OpRegion panel type/VBT.
- Study notes: split mentally into four roles: discovery/setup, mailbox RPC (`swsci()`), asynchronous ASLE work handling, and lifecycle hooks (register/resume/suspend/cleanup). The VBT path first tries RVDA, then mailbox #4.

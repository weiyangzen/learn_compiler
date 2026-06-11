# Research: sources/bpf-next/drivers/platform/surface/surfacepro3_button.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/surface/surfacepro3_button.c`
- Purpose: ACPI-notify input driver for Surface Pro 3/4 button device (`VGBI`) handling power, home, and volume keys.
- Important symbols/config: HID filters `MSHW0028`/`MSHW0040`, object name check `VGBI`, notify codes `0xc0`-`0xc8`, and `_DSM` gating for `MSHW0040` via OEM Platform Revision.
- Integration role: allocates one input device, installs an ACPI device notify handler, converts notify codes into key events, and uses wakeup events during suspend.
- Dependencies: platform device with ACPI companion, input core, ACPI notify APIs, `_DSM` evaluation.
- Risks: `surface_button_check_MSHW0040()` treats absence/failure of `_DSM` as “bind here”; that is deliberate but firmware-fragile. Tablet mode notify is logged once and ignored.
- Study notes: the interesting part is the MSHW0040 filter, which prevents binding on newer devices sharing the same HID but different semantics.

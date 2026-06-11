# Research: sources/bpf-next/sound/hda/codecs/helpers/ideapad_hotkey_led.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/helpers/ideapad_hotkey_led.c`
Purpose: helper fixup for Lenovo Ideapad mute/mic-mute LED integration through the generic HDA LED cdev hooks.

Important symbols/configuration:
- Conditional on `CONFIG_IDEAPAD_LAPTOP`.
- `is_ideapad()` checks Lenovo subsystem vendor (`0x17aa`) plus ACPI IDs `LHK2019` or `VPC2004`.
- `hda_fixup_ideapad_acpi()` registers mute and micmute LED cdevs during `HDA_FIXUP_ACT_PRE_PROBE`.

Dependencies/integration:
- Requires ACPI and LED support when enabled.
- Intended for inclusion from codec drivers that already use HDA fixup infrastructure.

Risks:
- Matching is intentionally broad at vendor level but narrow at ACPI level; wrong ACPI exposure could miss a supported machine or incorrectly match a sibling platform.
- The disabled-config stub silently does nothing, so behavior depends entirely on kernel config.

Study notes:
- This is pure platform-detection glue; there is no codec programming here.
- Compare with `thinkpad.c`; the pattern is nearly identical with different ACPI IDs.

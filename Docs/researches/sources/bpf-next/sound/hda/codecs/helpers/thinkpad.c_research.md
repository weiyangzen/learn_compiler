# Research: sources/bpf-next/sound/hda/codecs/helpers/thinkpad.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/helpers/thinkpad.c`
Purpose: helper fixup for ThinkPad mute/mic-mute LED registration via ACPI device detection.

Important symbols/configuration:
- Conditional on `CONFIG_THINKPAD_ACPI`.
- `is_thinkpad()` checks Lenovo subsystem vendor plus ACPI IDs `LEN0068`, `LEN0268`, or `IBM0068`.
- `hda_fixup_thinkpad_acpi()` registers generic mute LED devices at `HDA_FIXUP_ACT_PRE_PROBE`.

Dependencies/integration:
- Same inclusion/fixup model as Ideapad helper.
- Uses generic HDA LED helpers rather than codec-specific GPIO logic.

Risks:
- Platform identification is ACPI-name based and could be incomplete for newer ThinkPads.
- Stubbed-out behavior when `CONFIG_THINKPAD_ACPI` is off can make LED support appear “missing” without code changes.

Study notes:
- Minimal helper; useful mainly for understanding how laptop-brand LED support is hooked into codec fixups.

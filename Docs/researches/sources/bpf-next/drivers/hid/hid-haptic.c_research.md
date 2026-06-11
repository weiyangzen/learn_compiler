# Research: sources/bpf-next/drivers/hid/hid-haptic.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-haptic.c`
Purpose: shared HID haptics library implementing FF_HAPTIC support for HID devices that expose haptic usages and reports.

- Important symbols/config: mapping helpers (`hid_haptic_feature_mapping`, `hid_haptic_input_mapping`, `hid_haptic_input_configured`); effect/report builders (`fill_effect_buf`, `switch_mode`); FF callbacks (`hid_haptic_upload_effect`, `hid_haptic_playback`, `hid_haptic_erase`, `hid_haptic_destroy`); `hid_haptic_init()` does full allocation/setup.
- Dependencies: HID report model, Linux force-feedback core, workqueues, input multitouch pressure metadata.
- Integration role: intended to be called by concrete HID drivers during feature/input mapping and later initialized once the relevant auto/manual trigger reports are discovered. It builds report buffers per effect and submits them with `hid_hw_output_report` or raw-request fallback.
- Risks: `fill_effect_buf()` leaves `value` undefined for unrecognized usages before assigning `field->value[j]`; `hid_haptic_erase()` appears logically broken because `effect_set_default()` sets usage to NONE, so PRESS/RELEASE branches are unreachable in visible code; correctness depends on callers populating `hid_haptic_device` fields before `hid_haptic_init()`.
- Study notes: the most important conceptual split is autonomous device mode vs host-controlled mode, toggled through the auto-trigger report.

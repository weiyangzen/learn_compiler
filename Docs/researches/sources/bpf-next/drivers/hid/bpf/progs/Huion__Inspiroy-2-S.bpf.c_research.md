# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__Inspiroy-2-S.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Inspiroy-2-S.bpf.c`
- Purpose: HID-BPF fixup for Huion Inspiroy 2 S that normalizes three HID nodes across firmware mode and vendor/raw mode, rewrites broken report descriptors, and converts vendor/raw events into usable pen/pad reports.
- Important symbols/config: `VID_HUION`, `PID_INSPIROY_2_S`, descriptor/report length constants, `UDEV_PROP_HUION_FIRMWARE_ID`, `EXPECTED_FIRMWARE_ID`, and stateful globals `last_button_state`, `last_tip_state`, `last_sec_barrel_state`, `force_tip_down_count`.
- Dependencies: relies on `hid_bpf.h`, `hid_bpf_helpers.h`, and `hid_report_helpers.h` macros to synthesize HID descriptors (`fixed_rdesc_pad`, `fixed_rdesc_pen`, `fixed_rdesc_vendor`) and disabled vendor-only placeholder descriptors.
- Integration role: `hid_fix_rdesc` selects replacement descriptors by original `hctx->size`; `inspiroy_2_fix_events` remaps firmware pad shortcut reports into synthetic pad reports and rewrites raw vendor reports into either pad or pen payloads; `probe` only binds to expected descriptor sizes.
- Risks: descriptor routing is size-based, so firmware descriptor changes can break matching; button/wheel mapping is hardcoded from observed values; global state assumes serialized event flow and may misbehave if report ordering changes; forced tip preservation around secondary barrel transitions is heuristic.
- Study notes: vendor mode is always fixed even without udev metadata; firmware-mode pad reports are collapsed to one-button-plus-wheel semantics; disabled descriptors suppress duplicate silent nodes when the firmware ID prefix indicates raw mode is active.

# Research: sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas13Gen3.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Huion__Kamvas13Gen3.bpf.c`
- Purpose: enables vendor-mode-first support for Kamvas 13 Gen 3, replacing inadequate vendor descriptors with a pen+custom-pad descriptor and translating raw vendor reports for pen, buttons, wheels, and battery-related device suppression.
- Important symbols/config: descriptor sizes (`36/368/108`), vendor report subtype constants (`0x08`, `0x00`, `0x0e`, `0x0f`), `CUSTOM_PAD_REPORT_ID`, `UDEV_PROP_HUION_FIRMWARE_ID`, `EXPECTED_FIRMWARE_ID`, and `last_button_state`.
- Dependencies: heavy use of `hid_report_helpers.h` to build `fixed_rdesc_vendor`; disabled tablet/wheel descriptors rely on `FixedSizeVendorReport`; event logic assumes 14-byte vendor reports.
- Integration role: `hid_fix_rdesc_huion_kamvas13_gen3` disables firmware-mode tablet/wheel nodes when the firmware ID prefix matches vendor mode, but always fixes the vendor descriptor; `hid_fix_event_huion_kamvas13_gen3` inverts Y tilt for pen reports and emits synthetic pad reports with separate top/bottom wheel axes.
- Risks: simultaneous button holds are explicitly known-bad in vendor mode and filtered only heuristically; pen eraser/invert semantics are intentionally incomplete because only a non-eraser pen was observed; descriptor selection again depends on exact descriptor sizes.
- Study notes: the custom pad report encodes buttons 1-7 plus two wheel channels (`Wheel` and `AC Pan`); wheel direction bytes are normalized from `{1,2}` to `{+1,-1}`; vendor button auto-repeat behavior is documented in comments and influences the filtering policy.

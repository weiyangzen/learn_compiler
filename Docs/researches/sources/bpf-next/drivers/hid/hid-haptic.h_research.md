# Research: sources/bpf-next/drivers/hid/hid-haptic.h

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-haptic.h`
Purpose: shared declarations and stubs for HID haptics support.

- Important symbols/config: waveform ordinals `HID_HAPTIC_ORDINAL_WAVEFORMNONE/STOP`, modes `HID_HAPTIC_MODE_DEVICE/HOST`, `struct hid_haptic_effect`, `struct hid_haptic_device`, and `CONFIG_HID_HAPTIC`-guarded function prototypes/stubbed inline fallbacks.
- Dependencies: HID core types, input/FF types referenced through included headers.
- Integration role: lets individual HID drivers compile against a common interface regardless of whether haptics support is enabled.
- Risks: header exposes many mutable fields in `struct hid_haptic_device`, so callers must respect initialization ordering themselves.
- Study notes: use this alongside `hid-haptic.c` to understand required state each client driver must fill before calling `hid_haptic_init()`.

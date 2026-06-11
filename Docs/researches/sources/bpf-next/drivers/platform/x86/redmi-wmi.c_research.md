# Research: sources/bpf-next/drivers/platform/x86/redmi-wmi.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/redmi-wmi.c`
- Purpose: WMI hotkey driver for Xiaomi Redmibook laptops, translating 32-byte WMI event payloads into input events.
- Important symbols/configuration: GUID `46C93E13-EE9B-4262-8488-563BCA757FEF`; `redmi_wmi_keymap[]` mixes real keys and ignored firmware events; AI button handling uses `AI_KEY_VALUE_MASK` to distinguish press/release positions.
- Dependencies/integration: WMI bus driver with `.notify`, sparse-keymap input, and a mutex guarding multi-event key sequences. `no_singleton = true` allows multiple WMI devices.
- Risks: payload parsing assumes little-endian 32-bit scancodes at the start of a buffer of at least 32 bytes; unknown codes are only `dev_dbg()`, so missing mappings are quiet in production; AI key is special-cased because firmware does not use the normal autorelease model.
- Study notes: most of the file is the keymap. Runtime logic is simple: validate buffer, decode scancode, find entry, apply the AI quirk, report via sparse-keymap.

# Research: sources/bpf-next/drivers/platform/x86/intel/hid.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/hid.c`
- Purpose: Intel HID ACPI event driver handling hotkeys, optional 5-button array, and sometimes tablet-mode switch reporting.
- Important symbols: ACPI/DSM method abstraction (`intel_hid_execute_method()`, `intel_hid_evaluate_method()`), keymaps, DMI allowlists for button array and VGBS/tablet mode, `notify_handler()`.
- Dependencies/integration: ACPI notifications, input/sparse-keymap, suspend/wakeup, DMI, `dual_accel_detect.h`.
- Risks/study notes: behavior is heavily platform-gated because firmware is inconsistent; dynamic switch enablement on first event avoids bad VGBS values; wake behavior differs depending on `wakeup_mode` and presence of button-array input device.

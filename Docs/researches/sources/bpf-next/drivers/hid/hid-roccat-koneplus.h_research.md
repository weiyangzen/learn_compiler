# Research: sources/bpf-next/drivers/hid/hid-roccat-koneplus.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-koneplus.h`
Purpose: protocol schema for Kone[+]/XTD command sizes, control selectors, profile records, special button reports, and driver cache state.

Important symbols/configuration: key structs are `koneplus_actual_profile`, `koneplus_info`, `koneplus_mouse_report_button`, and `koneplus_roccat_report`; enums define command numbers and report button types such as `PROFILE`, `QUICKLAUNCH`, `TIMER`, `CPI`, `SENSITIVITY`, and `MULTIMEDIA`. `struct koneplus_device` only caches active profile plus lock/char-dev state.

Integration role and risks: it underpins the sysfs ABI and char-device event ABI used by `hid-roccat-koneplus.c`. Risk is limited semantic documentation for many binary payloads and duplicated command value `0x0c` for both `TCU` and `TCU_IMAGE`, which only works because direction/size distinguish them.

Study notes: the `0-4` profile numbering is explicit here and drives several off-by-one conversions in the `.c` file.

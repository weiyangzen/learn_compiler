# Research: sources/bpf-next/drivers/hid/hid-roccat-konepure.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-konepure.c`
Purpose: compact Roccat KonePure/Optical driver built almost entirely on the common Roccat helper macros. It exposes configuration blobs through sysfs and forwards special button reports to the Roccat char device.

Important symbols/configuration: local protocol is minimal, only `KONEPURE_MOUSE_REPORT_NUMBER_BUTTON` and `struct konepure_mouse_report_button`; sysfs bin attributes are emitted with `ROCCAT_COMMON2_BIN_ATTRIBUTE_*` macros for control, profile, profile_settings/buttons, macro, info, TCU, sensor, and talk. `konepure_init_specials()` only binds on the mouse interface and uses `struct roccat_common2_device` as runtime state.

Integration role and risks: this is the clearest “common framework” Roccat device in the subset, with almost no device-specific state beyond report forwarding. Risks are the same as the shared helper layer: opaque fixed-size blobs, interface-protocol dependence, and minimal validation on inbound events.

Study notes: useful reference for the simplest common-Roccat driver architecture.

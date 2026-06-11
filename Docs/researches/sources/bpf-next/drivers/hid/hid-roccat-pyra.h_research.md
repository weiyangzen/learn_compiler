# Research: sources/bpf-next/drivers/hid/hid-roccat-pyra.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-pyra.h`
Purpose: protocol map for Pyra settings, per-profile settings, info, event types, and driver cache layout.

Important symbols/configuration: `struct pyra_settings` contains only startup profile; `struct pyra_profile_settings` includes CPI, sensitivity, lighting, handedness, and checksum; event types distinguish profile stages, CPI, sensitivity, macro, shortcut, quicklaunch, tilt, and multimedia; `struct pyra_device` caches current profile/CPI plus all five profile-setting blobs.

Integration role and risks: sysfs binary payloads and runtime event decoding both depend on these packed layouts. Risks are several opaque/loosely documented fields and the two-step profile event model (`PROFILE_1` and `PROFILE_2`) that the driver must interpret carefully.

Study notes: this header is enough to understand why the driver can infer current CPI from cached profile settings.

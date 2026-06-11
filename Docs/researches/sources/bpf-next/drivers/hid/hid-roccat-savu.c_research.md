# Research: sources/bpf-next/drivers/hid/hid-roccat-savu.c

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-savu.c`
Purpose: Roccat Savu mouse driver that exposes common configuration blobs via sysfs and forwards special mouse reports to the Roccat char device. It does not cache profile state locally.

Important symbols/configuration: bin attributes are generated for control, profile, general, buttons, macro, info, and sensor; `savu_report_to_chrdev()` repacks `struct savu_mouse_report_special` into `struct savu_roccat_report`; `savu_init_specials()` only activates on the mouse interface and uses `struct roccat_common2_device`. Dependencies are the common Roccat helper layer and protocol constants in `hid-roccat-savu.h`.

Integration role and risks: it is a straightforward common-Roccat sidecar driver with almost no device-specific policy beyond report repackaging. Risks are trusting all mouse-interface reports enough to forward them and the lack of any local state to correlate multi-step events.

Study notes: useful as another minimal “common helper + event forwarder” example.

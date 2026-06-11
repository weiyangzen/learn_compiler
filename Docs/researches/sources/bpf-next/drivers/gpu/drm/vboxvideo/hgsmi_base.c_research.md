# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_base.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_base.c`
- Purpose: implements core HGSMI guest-to-host commands for reporting flag locations, capabilities, config queries, and cursor shape updates.
- Important symbols: `hgsmi_report_flags_location`, `hgsmi_send_caps_info`, `hgsmi_test_query_conf`, `hgsmi_query_conf`, `hgsmi_update_pointer_shape`.
- Dependencies/configuration: uses HGSMI buffer helpers from `vbox_hgsmi.c`, VBVA/HGSMI request structs and constants from `vboxvideo_guest.h`, `vboxvideo_vbe.h`, `hgsmi_channels.h`, `hgsmi_ch_setup.h`, and VirtualBox error codes from `linux/vbox_err.h`.
- Integration role: protocol layer used by mode setup, hotplug handling, and cursor upload paths; it translates driver operations into guest-heap HGSMI messages.
- Risks: cursor upload size calculation is subtle and intentionally preserves a legacy extra 4 bytes; host result handling maps multiple VirtualBox status codes into Linux errno with limited granularity.
- Study notes: commands are synchronous in style: allocate HGSMI buffer, populate, submit, read back status/fields, free.

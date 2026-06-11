# Research: sources/bpf-next/drivers/hid/hid-roccat-kovaplus.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-kovaplus.h`
Purpose: protocol definitions for Kova[+] settings, buttons, info, report types, and driver cache layout.

Important symbols/configuration: `struct kovaplus_profile_settings` and `struct kovaplus_profile_buttons` are the cached per-profile blobs; `struct kovaplus_mouse_report_button` and its type enums define the runtime event stream; `struct kovaplus_roccat_report` is the forwarded userspace format; `struct kovaplus_device` caches current profile/CPI/X/Y sensitivity plus all five profile blobs.

Integration role and risks: the header directly shapes both sysfs blob sizes and event decoding in the driver. Risks are opaque `data[]` regions and device-specific CPI encoding that requires translation (`1,2,4,7` mapped to 1-4 logical levels).

Study notes: the cached profile arrays explain why the `.c` file can reconstruct current CPI/sensitivity locally.

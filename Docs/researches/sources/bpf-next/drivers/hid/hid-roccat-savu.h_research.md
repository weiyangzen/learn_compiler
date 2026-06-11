# Research: sources/bpf-next/drivers/hid/hid-roccat-savu.h

Source group: `group-001865-01eef3c6c03d`
Grouped report: `Docs/researches/groups/group-001865-01eef3c6c03d_research.md`

## `sources/bpf-next/drivers/hid/hid-roccat-savu.h`
Purpose: small protocol header for Savu special reports and forwarded userspace report format.

Important symbols/configuration: `struct savu_mouse_report_special` models report number 3 with a type byte and two data bytes; enums define semantic types such as `PROFILE`, `QUICKLAUNCH`, `TIMER`, `CPI`, `SENSITIVITY`, and `MULTIMEDIA`; `struct savu_roccat_report` is the simplified forwarded form.

Integration role and risks: the `.c` file uses this header only for event forwarding, not configuration schema. Risk is limited documentation for how `data[2]` should be interpreted for each event type.

Study notes: the narrowed forwarded report explains why the Savu driver itself stays simple.

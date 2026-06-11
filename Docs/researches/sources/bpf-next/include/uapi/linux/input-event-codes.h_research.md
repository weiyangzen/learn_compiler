# Research: sources/bpf-next/include/uapi/linux/input-event-codes.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/input-event-codes.h`
- Purpose: giant constant table of Linux input event types/codes/properties intended for both C and devicetree inclusion.
- Important symbols: `INPUT_PROP_*`, `EV_*`, `SYN_*`, huge `KEY_*`/`BTN_*` namespace, `REL_*`, `ABS_*`, `SW_*`, `MSC_*`, `LED_*`, `REP_*`, `SND_*`, plus min/max/count macros.
- Dependencies/integration: intentionally only comments and `#define`s; included by kernel/userspace and device tree sources.
- Risks: cannot add enums/structs here because DTS includes it. Numeric assignments are core ABI for `/dev/input/event*`, udev modaliases, libinput, etc.
- Study notes: alias defines (`KEY_HANGUEL`, `BTN_A`, `KEY_SCREENLOCK`) matter for compatibility; reserved holes are documented and significant.

# Research: sources/bpf-next/drivers/usb/typec/altmodes/thunderbolt.c

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/typec/altmodes/thunderbolt.c`
- Purpose: Type-C Thunderbolt 3 Alternate Mode driver implementing ordered enter/exit across SOP, SOP’, SOP”, cable discovery, and modal notifications.
- Important symbols: `struct tbt_altmode`, `enum tbt_state`, `tbt_ready()`, `tbt_enter_modes_ordered()`, `tbt_altmode_vdm()`, `tbt_cable_altmode_vdm()`, `tbt_altmode_activate()`.
- Dependencies: Type-C altmode/cable APIs, PD VDO helpers, Thunderbolt VDO macros from `typec_tbt.h`, workqueues, mutexes.
- Integration role: registers as a `typec_altmode_driver` for `USB_TYPEC_TBT_SID`, discovers eMarker cable state, prepares `enter_vdo`, and coordinates port plus cable altmode transactions.
- Risks: ordering is the key behavior. Entry follows SOP’ -> SOP” -> port; exit reverses that. State bugs here would leave cable/port mode activation mismatched.
- Risks: the driver tolerates absent SOP’/SOP” plugs and falls back to port-only entry, but only after cleaning up held plug refs; that downgrade path is easy to get wrong.
- Study notes: `tbt_ready()` caches cable/plugs and constructs `enter_vdo` from both port and cable characteristics, including active/passive, speed, retimer, optical, and link-training bits.

# Research: sources/bpf-next/drivers/usb/typec/ucsi/thunderbolt.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/thunderbolt.c`
- **Purpose:** UCSI-side Thunderbolt altmode support parallel to the DP helper, but much thinner.
- **Important symbols:** `struct ucsi_tbt`, `ucsi_thunderbolt_set_altmode()`, enter/exit/vdm callbacks, deferred `ucsi_thunderbolt_work()`, and `ucsi_register_thunderbolt()`.
- **Dependencies:** Type-C Thunderbolt altmode API, PD VDO helpers, UCSI command path and connector mutex helpers.
- **Integration role:** Registers TBT port altmodes and translates enter/exit/VDM acknowledgement into `SET_NEW_CAM` plus synthetic ACK VDMs.
- **Risks:** Unlike DP, the VDM handler mostly echoes ACKs and does not inspect payloads beyond the header. `override == false` disables the custom control path entirely by returning the plain registered altmode with no private state.
- **Study notes:** This is intentionally simpler than `displayport.c`; most complexity is in UCSI core altmode registration and active-state tracking, not here.

# Research: sources/bpf-next/drivers/usb/typec/ucsi/displayport.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/displayport.c`
- **Purpose:** UCSI-side DisplayPort altmode glue between Type-C altmode callbacks and UCSI `SET_NEW_CAM` / mode-discovery behavior.
- **Important symbols:** `struct ucsi_dp`, `ucsi_displayport_enter()/exit()/vdm()`, status/config helpers, and `ucsi_register_displayport()`.
- **Dependencies:** Type-C DP altmode API, PD VDO helpers, core UCSI connector locking and command helpers.
- **Integration role:** Registers DP altmodes on the port, handles DP-enter/exit/configure/status VDM sequencing, and uses deferred work to send synthetic VDM responses back through the Type-C altmode layer after UCSI-side state changes.
- **Risks:** Mode entry is partially speculative: `enter()` may return success before the actual `SET_NEW_CAM`+configure flow finishes. Without `UCSI_CAP_ALT_MODE_OVERRIDE`, many operations downgrade to reporting-only and user-driven reconfiguration returns `-EOPNOTSUPP`.
- **Study notes:** The driver fakes/derives some DP status because UCSI does not expose the full partner Status Update VDO. `desc->vdo` is deliberately broadened in `ucsi_register_displayport()` to advertise all pin assignments because firmware reports are not trusted.

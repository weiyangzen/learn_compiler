# Research: sources/bpf-next/drivers/platform/chrome/cros_typec_vdm.h

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_typec_vdm.h`
- Purpose: small header exposing VDM forwarding helpers and the port altmode ops object.
- Important symbols: `extern const struct typec_altmode_ops port_amode_ops;`, `cros_typec_handle_vdm_attention()`, `cros_typec_handle_vdm_response()`.
- Dependencies/config: includes Type-C altmode API; relies on `struct cros_typec_data` from included users.
- Integration role: shared declaration point for the EC Type-C stack.
- Risks: forward declarations are minimal; the header assumes includers already know `struct cros_typec_data`.
- Study notes: its significance is ABI within the driver subtree, not standalone logic.

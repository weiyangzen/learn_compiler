# Research: sources/bpf-next/drivers/media/pci/bt8xx/dst_ca.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_ca.c`
- Purpose: Common Interface / CA userspace control path for DST hardware, exposing a DVB CA device and translating EN50221-style messages to DST-specific command packets.
- Important symbols/config: local verbosity levels; `dst_ci_command`, `dst_put_ci`, `ca_get_app_info`, `ca_get_ca_info`, `ca_get_slot_caps`, `ca_get_slot_info`, `ca_send_message`, `dst_ca_ioctl`, `dst_ca_attach`.
- Dependencies: DVB CA UAPI, `dst_common.h` transport/reset helpers, usercopy, and the same `dst_mutex` used by frontend protocol code.
- Integration role: optional companion device attached from DST frontend state; provides `CA_SEND_MSG`, `CA_GET_MSG`, slot/capability queries, and reset handling.
- Risks: much functionality is partial or stubbed (`ca_get_slot_descr`, simplistic read/write ops, several “will implement soon” comments). Message parsing/rewriting uses fixed-size buffers and limited validation, especially around ASN.1 lengths and copied payloads.
- Study notes: this is not a generic CI stack; it is a narrow translation layer over the DST MCU protocol. The `state->messages` buffer doubles as cache and reply storage, so later `CA_GET_MSG` behavior depends on prior commands.

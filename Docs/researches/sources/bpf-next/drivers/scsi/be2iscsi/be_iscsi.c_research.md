# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_iscsi.c

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be_iscsi.c`
Purpose: iSCSI transport-facing logic for sessions, connections, endpoints, iface sysfs/config operations, connection offload start, CID allocation, and endpoint teardown.

Important symbols/configuration:
- Session/conn lifecycle: `beiscsi_session_create()`, `beiscsi_session_destroy()`, `beiscsi_conn_create()`, `beiscsi_conn_bind()`, `beiscsi_conn_start()`.
- Endpoint lifecycle: `beiscsi_ep_connect()`, `beiscsi_open_conn()`, `beiscsi_ep_poll()`, `beiscsi_ep_disconnect()`, `beiscsi_conn_close()`.
- Interface management: `beiscsi_iface_create_default()`, `beiscsi_iface_destroy_default()`, `beiscsi_iface_set_param()`, `beiscsi_iface_get_param()`.
- Host/endpoint parameter exposure: `beiscsi_get_host_param()`, `beiscsi_ep_get_param()`, `beiscsi_attr_is_visible()`.
- Resource management: `beiscsi_get_cid()`, `beiscsi_put_cid()`, `beiscsi_free_ep()`.
- Offload parameter packing: `beiscsi_set_params_for_offld()`.

Dependencies:
- libiscsi/scsi_transport_iscsi APIs and netlink attribute parsing.
- Internal helpers from `be_iscsi.h`, plus management/offload routines declared elsewhere (`be_main.h`/`be_mgmt.h`).

Integration role:
- This is the bridge between Linux iSCSI transport operations and BE firmware control/data paths.
- It turns user/kernel transport actions into firmware-managed TCP/iSCSI endpoints and binds them to HBA queue resources.

Risks:
- CID allocation/freeing is manual ring bookkeeping; leaks or double-frees would block new connections.
- `beiscsi_conn_close()` retries invalidate/upload but eventually frees CID even if close failed, so FW/driver state could diverge under repeated failure.
- Interface config path silently treats some unsupported params as non-fatal (`-EPERM` normalized to success).
- Endpoint/connection cross-links (`ep->conn`, `conn_table`, `ep_array`) require careful ordering to avoid stale completion handling.

Study notes:
- Main connection path is `ep_connect -> open_conn (FW TCP open) -> session_create/conn_create -> conn_bind -> conn_start`.
- Network interface sysfs support is intentionally narrow: one iface, IPv4/IPv6 basics, VLAN, gateway, DHCP/static.
- Host state exposure depends on `phba->state` bits set by firmware async/event code in `be_cmds.c`.

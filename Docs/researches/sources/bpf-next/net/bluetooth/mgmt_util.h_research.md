# Research: sources/bpf-next/net/bluetooth/mgmt_util.h

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/mgmt_util.h`
Purpose: declarations for mgmt utility helpers plus the concrete layouts for pending mgmt commands and pending mesh transmissions.

Important symbols/configuration:
- `struct mgmt_mesh_tx`: list node, socket owner, generated `handle`, and fixed inline parameter storage.
- `struct mgmt_pending_cmd`: opcode, `hdev`, copied params, owning socket, optional `skb`, `user_data`, and completion callback.
- Declares all send/event/pending/mesh helpers implemented in `mgmt_util.c`.

Dependencies/integration:
- Tight coupling to Bluetooth mgmt command payload structs such as `struct mgmt_cp_mesh_send`.
- Imported by mgmt feature files like `mgmt_config.c` and `msft.c`.

Risks:
- Fixed-size inline buffers in `mgmt_mesh_tx` mean ABI growth in `struct mgmt_cp_mesh_send` or caller misuse could create overflow pressure.
- Callers must obey locking/lifetime rules that are only implicit here.

Study notes:
- This header is the subsystem-private contract for mgmt helper code, not a UAPI header.

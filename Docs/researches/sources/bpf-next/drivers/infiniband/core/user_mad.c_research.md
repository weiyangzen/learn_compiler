# Research: sources/bpf-next/drivers/infiniband/core/user_mad.c

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/user_mad.c`
Purpose: userspace MAD/SMI/GSI character-device interface. It registers per-port `umad`/`issm` devices, manages MAD agents per open file, and moves MAD send/receive traffic between userspace and kernel MAD core.

Important symbols/configuration:
- Device model: `ib_umad_device`, `ib_umad_port`, `ib_umad_file`, `ib_umad_packet`.
- Limits/minors: `IB_UMAD_MAX_AGENTS`, `MAX_UMAD_RECV_LIST_SIZE`, fixed/dynamic major/minor layout.
- Core handlers: `send_handler()` and `recv_handler()` convert MAD completions/receives into queued `ib_umad_packet`s.
- I/O paths: `ib_umad_read()`, `ib_umad_write()`, `copy_recv_mad()`, `copy_send_mad()`, `copy_rmpp_mad()`.
- Agent control/ioctl: `ib_umad_reg_agent`, `ib_umad_reg_agent2`, `ib_umad_unreg_agent`, `ib_umad_enable_pkey`.
- SM device path: `ib_umad_sm_open()` / `ib_umad_sm_close()` toggle `IB_PORT_SM`.

Dependencies:
- RDMA MAD core: `ib_register_mad_agent`, `ib_post_send_mad`, `ib_free_recv_mad`, `ib_create_send_mad`, RMPP helpers, AH creation.
- Device/client plumbing via `ib_client`, cdev/class sysfs APIs, network namespace access checks.

Integration role:
- Exposes low-level management datagram access to userspace tools/daemons.
- Provides both generic MAD traffic (`umad`) and exclusive subnet-manager capability toggling (`issm`) per port.
- Publishes ABI/device info through class attributes and `ib_client.get_nl_info`.

Risks:
- Send-list duplicate filtering is protocol-sensitive; the code intentionally rejects some same-TID cases more aggressively than the spec minimally requires.
- Receive queue growth is bounded, but still large; dropped packets occur once `recv_list_size` exceeds `MAX_UMAD_RECV_LIST_SIZE`.
- File/port teardown is heavily concurrent with agent callbacks and device removal; `agents_dead` plus `file_mutex`/`mutex` ordering is critical.
- Legacy ABI handling (`use_pkey_index`, old/new headers, compat method mask packing) is easy to break.

Study notes:
- The open file is the unit of agent namespace: agent IDs are per-file, not global.
- `ib_umad_write()` is the best place to understand outbound MAD assembly, AH derivation, TID rewriting, and RMPP handling.

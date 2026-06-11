# Research: sources/bpf-next/drivers/vdpa/pds/vdpa_dev.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/vdpa_dev.c`
Purpose: main Pensando vDPA device implementation. It defines vDPA config ops, device-add/device-del management callbacks, queue state handling, IRQ management, event-notifier hookup, and management capability discovery.

Important symbols/configuration: `pds_vdpa_ops` is the vDPA ops table; `pds_vdpa_set_status()` orchestrates IRQ allocation, firmware status updates, queue notify mapping, MAC restore, and IRQ teardown; `pds_vdpa_set_vq_ready()` translates queue readiness into adminq init/reset commands; `pds_vdpa_get_mgmt_info()` fetches `ident` via PF adminq DMA and populates `vdpa_mgmt_dev`.

Dependencies/integration: depends on adminq wrapper functions from `cmds.c`, virtio-modern access (`vp_modern_*`), PDS event notification (`pdsc_register_notify`), auxiliary-layer state, and core vDPA management APIs.

Risks: only one live vDPA device per VF is supported; `set_vq_state/get_vq_state` reject access while queues are enabled; used index is forced equal to avail index for interoperability, which may simplify migration semantics but hides partial progress; it advertises `VIRTIO_NET_F_MAC` even when hardware lacks it, then strips it before programming hardware in `set_driver_features()`; IRQ allocation requests one vector per queue, so device limits directly constrain max queues.

Study notes: the code distinguishes `supported_features` from `negotiated_features`, and also between firmware capability (`ident.hw_features`) and management policy (features user may provision via netlink). That separation matters when tracing user-configured device features.

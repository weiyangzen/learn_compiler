# Research: sources/bpf-next/drivers/scsi/fcoe/fcoe.c

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fcoe/fcoe.c`
- Purpose: main software FCoE transport driver. It binds an `fc_lport`/`Scsi_Host` to a Linux `net_device`, manages RX/TX encapsulation, FIP/FCoE packet hooks, DDP hooks, vport lifecycle, and module init/exit.
- Important symbols/configuration: module params `ddp_min`, `debug_logging`, `e_d_tov`, `r_a_tov`; global `fcoe_config_mutex`, `fcoe_wq`, `fcoe_hostlist`, per-CPU `fcoe_percpu`; templates `fcoe_sysfs_templ`, `fcoe_libfc_fcn_templ`, `fcoe_nport_fc_functions`, `fcoe_vport_fc_functions`, `fcoe_shost_template`; transport registration via `fcoe_sw_transport`.
- Dependencies/integration: heavy coupling to `libfc`, `libfcoe`, FC transport, SCSI midlayer, netdevice notifier/DCB notifier, VLAN helpers, and netdev offload callbacks such as `ndo_fcoe_enable`, `ndo_fcoe_ddp_*`, `ndo_fcoe_get_hbainfo`, `ndo_fcoe_get_wwn`. `fcoe_if_create()` is the central constructor path tying interface creation, lport config, shost config, libfc config, and exchange-manager setup together.
- Data path notes: `fcoe_rcv()` validates and CPU-shards incoming FCoE frames into per-CPU work queues; `fcoe_recv_frame()` linearizes, strips headers/trailers, validates CRC/version, then hands frames to `fc_exch_recv()`. `fcoe_xmit()` builds Ethernet/FCoE headers, applies CRC offload or software CRC, supports VLAN hw tagging and FCoE LSO, then sends through `fcoe_port_send()`.
- Risks/study notes: locking is spread across RTNL, `fcoe_config_mutex`, per-lport mutexes, per-CPU queue locks, and workqueue context, so teardown races are a primary study area. Visible sharp edges include `fcoe_hostlist_lookup()` dereferencing `fcoe` before null-checking it, `fcoe_fdmi_info()` leaking `fdmi` on `ndo_fcoe_get_hbainfo()` failure, and `fcoe_recv_frame()` ignoring the return value of `skb_linearize()`. Also note the driver explicitly rejects bond masters and supports shared offload exchange managers across VLANs on the same real device.

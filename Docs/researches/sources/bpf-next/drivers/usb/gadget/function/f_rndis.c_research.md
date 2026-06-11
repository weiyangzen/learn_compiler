# Research: sources/bpf-next/drivers/usb/gadget/function/f_rndis.c

Source group: `group-003417-e2c63fcad193`
Grouped report: `Docs/researches/groups/group-003417-e2c63fcad193_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_rndis.c`
- Purpose: provides an RNDIS Ethernet gadget function, combining a control channel (CDC-encapsulated RNDIS RPC) with bulk data transport and a notification endpoint.
- `struct f_rndis` embeds `struct gether`, interface IDs, host MAC, vendor/manufacturer metadata, `struct rndis_params *`, and notify endpoint/request state with `atomic_t notify_count`.
- Descriptor sets model the usual RNDIS shape: IAD, ACM-like control interface, data interface, interrupt notification endpoint, and bulk IN/OUT endpoints for FS/HS/SS. Configfs also supports OS descriptors when `cdev->use_os_string` is enabled.
- Control plane: `rndis_setup()` handles `SEND_ENCAPSULATED_COMMAND` and `GET_ENCAPSULATED_RESPONSE`; `rndis_command_complete()` parses host commands via `rndis_msg_parser()`, while `rndis_response_available()` / `rndis_response_complete()` send and coalesce RESPONSE_AVAILABLE notifications.
- Data plane: `rndis_add_header()` prepends RNDIS packet headers for TX, `rndis_rm_hdr` is used for RX unwrap, and `rndis_set_alt()` activates control and data interfaces, configures endpoints by speed, forces `is_zlp_ok = false`, calls `gether_connect()`, and binds filter state into `rndis_params`.
- `rndis_open()` / `rndis_close()` report link state and bitrate to the RNDIS engine. `rndis_disable()` uninitializes RNDIS, disconnects Ethernet, and disables the notify endpoint.
- Integration role: depends heavily on `u_ether`, `u_rndis`, and `rndis.h`; configfs attributes are mostly macro-generated (`dev_addr`, `host_addr`, `qmult`, `ifname`, `class`, `subclass`, `protocol`); `rndis_borrow_net()` lets another owner supply the netdev.
- Risks/study notes: bind mutates global static descriptors and strings; correct netdev attach/detach depends on `bind_count`/`borrowed_net`; the comment explicitly notes that “early activation” before a nonzero packet filter is architecturally awkward; notification lifetime is manually managed.

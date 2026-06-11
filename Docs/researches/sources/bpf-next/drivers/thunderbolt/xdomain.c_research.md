# Research: sources/bpf-next/drivers/thunderbolt/xdomain.c

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/thunderbolt/xdomain.c`
Purpose: implements Thunderbolt/USB4 XDomain discovery and control-plane messaging between hosts, including the handshake state machine, property exchange, service enumeration, lane bonding coordination, and DMA path/HopID management APIs.

Important symbols/configuration: the state machine is driven by `xd->state` and delayed works (`state_work`, `properties_changed_work`) across states like `UUID`, `LINK_STATUS`, `PROPERTIES`, `ENUMERATED`, `ERROR`; `tb_xdomain_match()/copy()` define config-packet correlation; `tb_xdp_*_request/response()` implement concrete XDomain protocol messages; `update_property_block()` rebuilds locally exported property blocks from global `xdomain_property_dir`; `enumerate_services()` turns remote property directories into child `tb_service` devices; `tb_xdomain_lane_bonding_enable()` and related helpers manage dual-lane link bonding; `tb_xdomain_alloc_*_hopid()` expose bounded HopID allocation.

Dependencies: depends on the Thunderbolt control channel (`tb_ctl`, `tb_cfg_request_*`), UUID/property infrastructure, workqueues, runtime PM, lane adapter register helpers, device core, and bus/service plumbing. Global `xdomain_lock` serializes shared property/protocol-handler state and is explicitly ordered before per-`xd->lock`.

Integration role: this is the host-to-host discovery layer above raw route access. It turns a physical XDomain connection into a registered `thunderbolt_xdomain` device with sysfs attributes and child service devices, and exposes exported symbols for service drivers and path setup.

Risks: complex asynchronous retry/error behavior; message acceptance depends on strict length/UUID/route matching; property updates use generation numbers and may skip stale blocks; lane bonding can partially fail and falls back to single-lane enumeration; request handling is workqueue-based, so timing and state races matter; several code paths assume the topology object still exists once queued.

Study notes: the highest-value reading path is `tb_xdomain_add()` -> `start_handshake()` -> `tb_xdomain_state_work()` plus `tb_xdp_handle_request()`. Service-driver integration lives around `tb_register_protocol_handler()`, `tb_register_service_driver()`, and property directory registration.

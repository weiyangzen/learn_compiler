# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_proxy.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_port_proxy.c`
- Purpose: Port registry/router. Owns static port definitions, allocates the port proxy object, maps RX channels and queues to `t7xx_port` instances, resets per-port sequence numbers, and dispatches received CLDMA SKBs.
- Important symbols: `t7xx_port_conf[]` for normal mode, `t7xx_early_port_conf[]` for fastboot/dump mode, `t7xx_port_proxy_recv_skb()`, `t7xx_port_proxy_set_cfg()`, `t7xx_proxy_debug_ports_show()`.
- Dependencies/integration: Connects modem boot state/FSM to CLDMA queue layout and WWAN/debug/control port creation. Normal vs early config switches the active port universe during boot-stage transitions.
- Risks: Static config is the only source of channel-to-port mapping here; a wrong `rxq_index`/`path_id` pairing silently misroutes traffic. Debug ports are skipped during initial port init and only toggled later via sysfs.
- Study notes: The dispatch path is: CLDMA queue -> parse `ccci_header` -> find port by channel/path -> strip header -> invoke `port_conf->ops->recv_skb()`.

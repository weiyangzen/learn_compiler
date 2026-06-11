# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mac.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mac.c`
- Purpose: ASIC MAC/queue datapath bring-up, link state handling, pause-storm protection, firmware-backed sensor reads, and MAC/PCS/FEC/stat collection.
- Important symbols/config: `fbnic_mac_init_axi/qm/rxb/txb()` program AXI request/payload sizing, QM timing, FIFO layout, DWRR, MTU workaround, and queue calendars; `fifo_config[]` hard-codes RX buffer partitioning; `fbnic_mac_asic` is the concrete vtable bound by `fbnic_mac_init()`.
- Dependencies/integration: heavy use of register macros plus `rd32/wr32/wrfl`; couples to `fbnic_netdev` via `netdev_priv()` for FEC state, to firmware completion/mailbox APIs for sensors, and to phylink via `prepare/get_link/link_up/link_down`.
- Risks/study notes: many hardware assumptions are embedded in literals and comments (`704` outstanding beats, `4 * HZ` PMD training delay, MTU `+1` workaround, fixed pause/drop/ECN thresholds). Stats handling mixes clear-on-read and delta-from-old-register semantics, so reset/read ordering matters.

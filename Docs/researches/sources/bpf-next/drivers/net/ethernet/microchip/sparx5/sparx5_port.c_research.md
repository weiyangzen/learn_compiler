# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_port.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_port.c`
- Purpose: core port/PCS/MAC configuration engine: link-status decode, interface/speed validation, device switching between low/high-speed blocks, flow control, SerDes setup, initialization, and QoS classifier/rewrite programming.
- Important symbols: `sparx5_get_port_status()` dispatches between DEV2G5 and SFI/Base-R status readers; `sparx5_port_verify_speed()` enforces interface/speed compatibility; `sparx5_port_pcs_set()` handles device switch + disable + PCS programming; `sparx5_port_config()` applies runtime MAC/queue settings; `sparx5_port_init()` performs one-time per-port hardware setup.
- Dependencies: extensive register programming via `spx5_*`; variant ops from `sparx5->data->ops`; PHY helpers (`phy_set_media/speed/reset/mode_ext`); inline helpers from `sparx5_port.h`; QoS register definitions for PCP/DSCP mapping.
- Integration role: central hardware programming backend used by phylink, netdev open/stop, and switch initialization; QoS functions support port-level QoS configuration surfaces.
- Risks: many branches depend on port class and chip variant, so wrong `ops` tables would misprogram hardware; disable/flush sequence is timing-sensitive and polls shared queue resources; some comments and conditions suggest tricky cases around QSGMII, Base-R switching, and shadow devices.
- Study notes: `sparx5_port_fifo_sz()` derives stop-watermark from core clock and a per-port taxi-distance table; `sparx5_port_max_tags_set()` configures both DEV2G5 and DEV10G MAC tag awareness; QoS rewrite paths program both ingress classification and egress remarking tables.

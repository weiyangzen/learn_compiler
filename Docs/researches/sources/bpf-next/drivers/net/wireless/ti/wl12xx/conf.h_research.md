# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/conf.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/conf.h`
- Purpose: wl12xx private configuration schema fragments, mainly RF compensation tables and Soft Gemini parameter indices.
- Important symbols/config: `CONF_TX_PWR_COMPENSATION_LEN_{2,5}` size per-band compensation arrays; `struct wl12xx_conf_rf` and `struct wl12xx_priv_conf` store per-platform private config; `enum wl12xx_sg_params` indexes a large coexistence parameter table.
- Dependencies/integration: consumed by wl12xx `main.c` static defaults and by `cmd.c` when programming RF parameters.
- Risks/study notes: enum values are array indices into config blobs, so order is effectively ABI for driver-internal configuration serialization.

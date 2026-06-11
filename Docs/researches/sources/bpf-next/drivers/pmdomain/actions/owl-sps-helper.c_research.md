# Research: sources/bpf-next/drivers/pmdomain/actions/owl-sps-helper.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/actions/owl-sps-helper.c`
Purpose: shared low-level helper that toggles SPS power-gate bits and waits for acknowledgement. Important symbols: `OWL_SPS_PG_CTL` and exported function `owl_sps_set_pg(void __iomem *base, u32 pwr_mask, u32 ack_mask, bool enable)`. Dependencies: MMIO reads/writes and microsecond delay polling. Integration role: abstracts the register handshake used by Actions SPS domain drivers; `owl-sps.c` calls this for each domain on/off transition. Risks: timeout is fixed at 5 ms in 50 µs polling steps; success criteria assume ack bits exactly mirror enabled/disabled state; no locking is present, so callers must serialize if necessary. Study notes: this file is intentionally tiny; understanding the timeout loop is enough.

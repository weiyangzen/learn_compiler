# Research: sources/bpf-next/drivers/ptp/ptp_ines.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_ines.c`
- Purpose: platform driver for the ZHAW InES FPGA PTP timestamping core, exposing three `mii_timestamper` channels backed by one shared clock/register block.
- Important symbols/config: dense register map macros (`GLOBAL`, `PORT_CONF`, `TS_STAT_*`, FIFO status bits), fixed topology constants (`INES_N_PORTS=3`, `INES_FIFO_DEPTH=90`, `INES_MAX_EVENTS=100`), and per-port state in `struct ines_port` with RX event pool/list plus deferred TX timestamp completion.
- Dependencies: Linux PHY/MII timestamping APIs, PTP packet parsing/classification (`ptp_classify_raw`, `ptp_parse_header`, `ptp_get_msgtype`), delayed work, OF/platform resource mapping, and `register_mii_tstamp_controller()`.
- Integration role: `ines_ptp_ctrl_probe()` maps MMIO, initializes per-port work/queues, registers the shared controller, and later `probe_channel()` binds each PHY-facing port by DT node and index.
- Risks: list insertion in probe uses `list_add_tail(&ines_clocks, &clock->list)`, which is reversed relative to normal `list_add_tail(new, head)` usage and looks like a hard bug; RX/TX FIFO matching relies on exact clock identity/port/sequence correlation and silently drops expired pool entries; one-step TX only applies to Sync/PDelayResp; no explicit hardware reset sequence is used despite reset bit definitions.
- Study notes: `ines_match()` is the semantic center for correlating hardware FIFO entries to packets; RX timestamps are cached in software because packet arrival and FIFO readout are decoupled, while TX uses a single outstanding `tx_skb` and delayed polling.

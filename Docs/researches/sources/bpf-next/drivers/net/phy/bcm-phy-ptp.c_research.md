# Research: sources/bpf-next/drivers/net/phy/bcm-phy-ptp.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/bcm-phy-ptp.c`
- Purpose: Broadcom PHY PTP support layer for BCM54210E-class hardware. It exposes a `struct mii_timestamper` for MAC/PHY timestamping and a `struct ptp_clock_info` PHC for time read/set/adjust, external timestamp, and 1PPS/perout.
- Important symbols/config: `struct bcm_ptp_private` is the core state holder. Register blocks are split across expansion registers for slice control, timestamp capture, NCO time/frequency, sync in/out, heartbeat capture, and interrupt/status. `bcm_ptp_clock_info` wires Linux PTP callbacks to hardware operations.
- Dependencies: heavy use of `bcm_phy_read_exp()/write_exp()` from `bcm-phy-lib.h`; PTP core (`ptp_clock_register`, `ptp_schedule_worker`, `ptp_clock_event`); packet classification helpers (`ptp_parse_header`, `ptp_get_msgtype`); PHY `mii_timestamper` hooks.
- Integration role: `bcm_ptp_probe()` is called from the generic Broadcom PHY driver and only accepts `PHY_ID_BCM54210E`. `bcm_ptp_config_init()` initializes the PHY’s network sync engine; `bcm_ptp_stop()` is used during suspend/shutdown paths.
- Risks: timestamp matching for TX is best-effort by `seq_id` and `msgtype`, with queue timeout/expiration logic that can drop stale SKBs. RX one-step mode strips inserted timestamps from packet data in-place. Several operations rely on polling `INTR_STATUS` without sleep; failures return timeout rather than retrying longer.
- Study notes: the framesync path is central. Time read/set/adjtime all route through `bcm_ptp_framesync_ts()` / `bcm_ptp_settime_locked()`, meaning the PHY’s frame-sync capture semantics are the real timebase boundary.

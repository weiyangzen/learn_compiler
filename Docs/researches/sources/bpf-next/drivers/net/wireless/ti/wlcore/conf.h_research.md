# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/conf.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/conf.h`
- Purpose: defines the driver/firmware configuration schema (`struct wlcore_conf`) and many rate, TX/RX, power-save, scan, coexistence, and recovery constants used throughout wlcore.
- Important configuration domains: rate bitmasks/indexes, RX thresholds/timeouts, TX rate classes and AC/TID config, connection monitoring/beacon filtering, PM/roam/scan/sched-scan settings, HT BA settings, memory sizing, fwlog, hangover, and recovery policy.
- Integration role: runtime code reads this structure from `wl->conf` to program ACX/command settings. Examples visible in this subset include AP aging/template retry limits, scan split timeout, dynamic PS timeout, fwlog output, beacon/DTIM behavior, and rate masks.
- ABI/schema details: `wlcore_conf_header` carries magic/version/checksum; `WLCORE_CONF_VERSION`, `WLCORE_CONF_MASK`, and `WLCORE_CONF_SIZE` define versioning/size expectations for serialized config files.
- Dependencies: used heavily by `cmd.c`, `debugfs.c`, and `init.c`; TX rate macros such as `CONF_TX_ENABLED_RATES`, `CONF_TX_MCS_RATES`, `CONF_TX_CCK_RATES`, and `CONF_TX_OFDM_RATES` directly shape firmware command payloads.
- Risks: many fields are range-sensitive and only lightly validated at write sites; packed on-disk/in-memory schema means version mismatches can corrupt interpretation; some rate index aliases intentionally overlap for MIMO/40 MHz cases and are easy to misuse.
- Study notes: focus on `conf_tx_settings`, `conf_conn_settings`, `conf_scan_settings`, and `conf_fwlog` first since those visibly drive command/init/debugfs behavior here.

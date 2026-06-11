# Research: sources/bpf-next/sound/soc/codecs/wsa884x.c

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/codecs/wsa884x.c`
Purpose: Newer SoundWire ASoC codec driver for Qualcomm WSA884x speaker amplifiers. Compared with WSA883x it supports more SoundWire sink ports, two regulators, richer gain/PBR configuration, and similar speaker-event plus hwmon temperature plumbing.

Important symbols/configuration: `struct wsa884x_priv` tracks regmap, regulator bulk data, SoundWire stream state, device mode, temperature state, and reset GPIO/control. Register definitions are much richer and use `FIELD_PREP` masks/shifts consistently. `wsa884x_defaults` seeds the regcache, `wsa884x_reg_init` applies post-enumeration tuning, `wsa884x_set_gain_parameters()` derives compander/isense/vsense/min-gain settings from `dev_mode` and `COMP` port enable, and `wsa884x_spkr_post_pmu()` adjusts receiver/speaker tuning plus current-limit policy.

Dependencies/integration: Integrates with SoundWire, ASoC, regmap, bulk regulators, reset/GPIO, runtime PM, and hwmon. Probe gets `vdd-io` and `vdd-1p8`, optional reset or fallback `powerdown` GPIO, optional `qcom,port-mapping`, registers SoundWire sink capabilities for six ports, starts regmap in cache-only mode until enumeration, and registers component/hwmon. The DAI is playback-only, one channel, up to 384 kHz.

Risks: `wsa884x_init()` is `void` and ignores all regmap write failures; the driver can silently declare hardware initialized after failed transport or sync. Cache-only mode before SoundWire attach is correct for deferred enumeration, but misordered status transitions would leave software state stale. Temperature reading again prioritizes plausibility over strict I/O error handling. `wsa884x_spkr_post_pmu()` hardcodes several “sane” downstream-derived values rather than using board data, so analog tuning assumptions are fixed in-driver.

Study notes: The main deltas versus WSA883x are the extra ports (`PBR`, `CPS`), receiver/speaker gain model, current-limit behavior tied to `PBR` port enable, and variant-specific `ANA_WO_CTL_0` programming for WSA8845H. `wsa884x_update_status()` explicitly syncs regcache on `SDW_SLAVE_ATTACHED`, unlike the simpler 883x path.

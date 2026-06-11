# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ptp.h

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ptp.h`
Purpose: shared PTP declarations plus the non-PTP stub layer when `CONFIG_NET_DSA_SJA1105_PTP` is disabled.

Important symbols/configuration: `SJA1105_TICK_NS` fixes hardware tick size at 8 ns; inline converters `ns_to_sja1105_ticks`, `sja1105_ticks_to_ns`, `future_base_time`, `ns_to_sja1105_delta`, `sja1105_delta_to_ns` are small ABI helpers used by PTP/TAS logic; `struct sja1105_ptp_cmd` and `struct sja1105_ptp_data` define the control/state layout when PTP is enabled.

Dependencies: includes `<linux/timer.h>` and assumes DSA/PTP types from transitive includes in `sja1105.h`.

Integration role: gives the rest of the driver a uniform call surface regardless of whether PTP support is built in; the `#else` branch preserves buildability by replacing functions with stubs or `NULL` hooks.

Risks: the disabled-config path intentionally changes several function-like interfaces into `NULL` macros, so call sites must only use them where nullable hooks are valid. The stub `struct sja1105_ptp_data` keeps only a mutex to satisfy users in `sja1105_main.c`.

Study notes: this header is small but important for understanding compile-time feature shaping and the shared tick/delta math.

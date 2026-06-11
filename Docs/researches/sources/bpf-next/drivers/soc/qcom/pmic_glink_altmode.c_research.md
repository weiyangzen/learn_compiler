# Research: sources/bpf-next/drivers/soc/qcom/pmic_glink_altmode.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/pmic_glink_altmode.c`
- Auxiliary client on top of PMIC GLINK that translates PMIC/USB-C notifications into Linux Type-C mux/retimer/orientation operations and DP HPD bridge events. It supports both older SC8180X-style notifications and newer SC8280XP-style payloads.
- Important symbols: `pmic_glink_altmode_request()`, `pmic_glink_altmode_callback()`, per-port worker `pmic_glink_altmode_worker()`, and the mode helpers `pmic_glink_altmode_enable_dp()`, `_enable_tbt()`, `_enable_usb4()`, `_enable_usb()`, `_safe()`. `ALTMODE_PAN_EN`/`ALTMODE_PAN_ACK` drive notification enable/ack.
- Dependencies/integration: `pmic_glink` client API, Type-C switch/mux/retimer APIs, USB DP/TBT/USB4 data helpers, and `drm_aux_hpd_bridge` for DP hotplug signaling. Child connector fwnodes provide `reg` indices and the mux/retimer/switch endpoints.
- Per-port state is cached in `struct pmic_glink_altmode_port` and applied asynchronously via workqueues, which keeps the RPMsg receive path lightweight. The callback decodes SVID/opcode from the GLINK header and maps it to DP/TBT/USB4 behavior.
- Risks/study notes: request/ack correlation is serialized globally with one completion because ACKs do not identify the request; throughput is therefore intentionally one control request at a time. Unknown mux states force safe mode. Mode interpretation is very hardware-format-specific, so SC8180X vs SC8280XP parsing is the first split to inspect.

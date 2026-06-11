# Research: sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-bbm.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-bbm.c`
- Purpose: NXP BBM vendor SCMI protocol implementing RTC/GPR/button-related control plus RTC/button notifications.
- Important symbols: protocol commands `IMX_BBM_*`, attribute extractors `GET_RTCS_NR`/`GET_GPRS_NR`, RTC notify/alarm flags, `struct scmi_imx_bbm_info`, notifier mapping `evt_2_cmd`, protocol ops `scmi_imx_bbm_proto_ops`, and event ops/report fill function.
- Dependencies/integration/risk/study notes: integrates as a vendor-matched `module_scmi_protocol` with `vendor_id`/`sub_vendor_id`. Risks include `scmi_imx_bbm_notify()` ignoring `src_id` for RTC enable and hardcoding `rtc_id=0`, plus `*src_id = r->rtc_evt` in report fill which looks like event-type rather than source ID.

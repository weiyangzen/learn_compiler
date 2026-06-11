# Research: sources/bpf-next/drivers/pmdomain/qcom/rpmpd.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/qcom/rpmpd.c`
Purpose: legacy Qualcomm RPM-SMD power-domain provider for older SoCs, sending enable/corner/floor votes over the SMD RPM interface. Important symbols: `struct rpmpd`, `struct rpmpd_req`, resource/operation key constants (`RPMPD_*`, `KEY_*`), `rpmpd_send_enable()`, `rpmpd_aggregate_corner()`, `rpmpd_set_performance()`, and per-SoC descriptor arrays with `max_state`. Dependencies/integration: depends on parent `qcom_smd_rpm` device, DT-compatible match tables, genpd onecell/subdomain setup, and SMD RPM write API. Risks/study notes: semantics differ from `rpmhpd` because this path explicitly toggles enable state and always sends VFC/VFL updates even when the domain is disabled; static objects are again reused across SoCs, so global mutable state and `sync_state` behavior are central.

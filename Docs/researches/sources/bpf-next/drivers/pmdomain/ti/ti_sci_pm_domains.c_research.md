# Research: sources/bpf-next/drivers/pmdomain/ti/ti_sci_pm_domains.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/ti/ti_sci_pm_domains.c`
Purpose: generic PM-domain provider built on TI SCI device get/put operations rather than direct registers. Important symbols: `ti_sci_genpd_provider`, `ti_sci_pm_domain`, `ti_sci_pd_power_on/off()`, suspend helper `ti_sci_pd_suspend()` for latency/wakeup constraints, and `ti_sci_pm_domain_probe()` which scans the entire DT for `power-domains` references targeting this provider. Dependencies/integration: requires `ti_sci_protocol`, publishes onecell domains with names like `pd:<idx>`, and optionally uses PM constraint ops if firmware exposes them. Risks/study notes: `ti_sci_pd_xlate()` accepts 1- or 2-cell specs but unconditionally assigns `exclusive = genpdspec->args[1]`, so 1-cell consumers can read garbage; domain enumeration is demand-driven by DT references, not by an authoritative firmware list.

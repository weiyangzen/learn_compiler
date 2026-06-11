# Research: sources/bpf-next/drivers/pmdomain/thead/th1520-pm-domains.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/thead/th1520-pm-domains.c`
Purpose: TH1520 generic PM-domain provider implemented over the T-HEAD AON firmware channel. Important symbols: static `th1520_pd_ranges[]` with firmware resource IDs and the hard-disabled AUDIO domain, `th1520_pd_power_on/off()`, `th1520_pd_xlate()` matching on firmware resource number, and `th1520_pd_pwrseq_gpu_init()` / `th1520_pd_reboot_init()` which spawn auxiliary devices. Dependencies/integration: depends on `thead,th1520-aon` firmware helpers and DT power-domain bindings, powers all non-disabled domains off during probe, then registers a onecell provider. Risks/study notes: the forced `th1520_pd_init_all_off()` policy can surprise consumers if firmware/bootloader expected a domain to stay up; the AUDIO exclusion is a deliberate firmware workaround and should be treated as platform knowledge, not generic logic.

# Research: sources/bpf-next/include/dt-bindings/power/imx8mq-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/imx8mq-power.h`
Purpose: i.MX8MQ main power-domain IDs and VPU subdomains. Important symbols: `IMX8M_POWER_DOMAIN_*` and `IMX8MQ_VPUBLK_PD_G1/G2`. Dependencies: none. Integration: DTS uses top-level domains for major islands and a child VPU-domain namespace for sub-block control. Risks/study: top-level prefix is `IMX8M_` while sub-block prefix is `IMX8MQ_`, which is easy to misread.

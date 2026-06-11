# Research: sources/bpf-next/drivers/pmdomain/xilinx/zynqmp-pm-domains.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/xilinx/zynqmp-pm-domains.c`
Purpose: preallocates up to 100 generic PM domains and lazily binds DT node IDs to them using ZynqMP firmware request/set-requirement APIs. Important symbols: `zynqmp_pm_domain`, `zynqmp_gpd_attach_dev()/detach_dev()` for first-user request/release, `zynqmp_gpd_power_on/off()` for capability changes, and `zynqmp_gpd_xlate()` which dynamically assigns unseen node IDs into empty slots. Dependencies/integration: consumes `xlnx-zynqmp` firmware helpers and registers the provider on the parent firmware node, not the platform device node itself. Risks/study notes: probe ignores the return value of `of_genpd_add_provider_onecell()`, cleanup only removes the provider, and the xlate-time mutation model plus fixed `ZYNQMP_NUM_DOMAINS` cap makes the mapping stateful and somewhat opaque.

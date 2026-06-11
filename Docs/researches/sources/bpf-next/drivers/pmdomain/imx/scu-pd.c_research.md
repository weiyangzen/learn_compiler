# Research: sources/bpf-next/drivers/pmdomain/imx/scu-pd.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/scu-pd.c`
- **Purpose:** SCFW/SCU-backed PM-domain provider for i.MX8QXP-style resource-controlled domains.
- **Important symbols/configuration:** `struct imx_sc_pm_domain` pairs a genpd with SCU resource ID; large `imx8qxp_scu_pd_ranges[]` table expands name/resource ranges into many domains; RPC message structs encode `SET_RESOURCE_POWER_MODE` and `GET_RESOURCE_POWER_MODE`. `imx_scu_pd_xlate()` maps phandle cell values to resource IDs instead of array indices.
- **Dependencies:** IMX SCU IPC/RM/PM firmware APIs, OF onecell provider registration, genpd core.
- **Integration role:** Builds a synthetic onecell provider containing every SCU-owned resource domain available to the partition. Consumers reference SCU resource IDs in `power-domains` cells and the custom xlate finds the matching genpd.
- **Risks:** Domain availability depends on SCU ownership checks (`imx_sc_rm_is_resource_owned()`), so the provider’s exposed domain set varies at runtime. Console-resource special handling keeps one resource on when `no_console_suspend` is active. The file comments document framework limitations and changed assumptions around attach/start behavior.
- **Study notes:** The big table is data, not flow. The core behavior is just SCU RPC on/off plus a custom phandle translator keyed by resource ID.

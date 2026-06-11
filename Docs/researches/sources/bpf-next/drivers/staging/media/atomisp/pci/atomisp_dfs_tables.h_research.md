# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_dfs_tables.h

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_dfs_tables.h`
- Purpose: declares the DFS (dynamic frequency scaling) rule/config types used by the ISP power/performance logic.
- Important symbols/configuration: `struct atomisp_freq_scaling_rule` models width/height/fps/run-mode to ISP frequency mapping; `struct atomisp_dfs_config` groups frequency bounds and a rule table; `dfs_config_cht_soc` is the exported Cherry Trail config.
- Dependencies: only `<linux/kernel.h>`.
- Integration role: consumed through `struct atomisp_device::dfs` in `atomisp_internal.h`; streaming code later calls `atomisp_freq_scaling(...)`.
- Risks: header only; behavior depends entirely on external tables not shown here.
- Study notes: useful for understanding why streaming start/stop toggles DFS modes, but actual policy lives elsewhere.

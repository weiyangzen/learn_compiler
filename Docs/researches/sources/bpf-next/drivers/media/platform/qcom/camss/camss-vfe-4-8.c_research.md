# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-4-8.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-4-8.c`
- Purpose: gen1 VFE v4.8 backend, another close relative of v4.7 with changed QoS/DS constants, a WM enable command register, and equal UB partitioning across VFE instances.
- Important symbols: `vfe_wm_enable()` is the notable backend-specific difference, issuing enable/disable commands through `VFE_0_BUS_IMAGE_MASTER_CMD`; `vfe_get_ub_size()` returns the same RDI UB size for all instances; `vfe_ops_gen1_4_8`/`vfe_ops_4_8` publish the backend.
- Dependencies/integration: same gen1 integration pattern as v4.7; generic logic supplies stream orchestration while this file supplies register recipes.
- Risks/study notes: because most functions are duplicated from v4.7, regression review should focus on the few changed control paths (`WM` enable semantics, QoS/DS tables, UB sizing) rather than rereading the whole file.

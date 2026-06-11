# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/Makefile

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/Makefile`
- Purpose: build recipe for the legacy `mtk-mdp` driver.
- Important configuration: aggregates `mtk_mdp_core.o`, `mtk_mdp_comp.o`, `mtk_mdp_m2m.o`, `mtk_mdp_regs.o`, `mtk_mdp_vpu.o`; adds VPU include path with `ccflags-y`.
- Dependencies: VPU headers under `drivers/media/platform/mediatek/vpu`.
- Integration role: ties the legacy MDP stack into a single module.
- Risks: compile depends on external header layout via extra include path.
- Study notes: no per-SoC source split here; SoC specialization is small and largely embedded in code.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/base.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/base.c`
Generic `nvkm_devinit` subdev lifecycle: helper forwards for `mmio`, `pll_set`, `meminit`, `disable`, and standardized `preinit/init/fini/dtor` behavior. Important configuration hook is `NvForcePost`, which overrides first-call posting decisions, and `fini()` forces full reinit on resume unless powering off. Integration is with VGA lock management and per-generation `nvkm_devinit_func`; risk is that most policy lives in callbacks, so base behavior is only as correct as backend-provided heuristics.

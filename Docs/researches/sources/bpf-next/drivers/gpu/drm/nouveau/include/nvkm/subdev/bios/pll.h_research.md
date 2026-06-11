# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/pll.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/pll.h`
PLL description types and parser. `struct nvkm_pll_vals` stores M/N/P values with endianness-aware unions; `enum nvbios_pll_type` names common PLL domains; `struct nvbios_pll` captures min/max/input/VCO constraints and special handling like `max_p_usable`. Integration role is BIOS-driven PLL programming support. Study note: the comment explains an important historical quirk around `log2P` limits.

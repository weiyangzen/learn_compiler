# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/boost.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/boost.h`
Boost-table parser declarations. `nvbios_boostE` models per-pstate min/max clocks; `nvbios_boostS` models per-domain percentage/min/max shaping. Integration role is boost policy extraction for clock/voltage management. Study note: matching helpers suggest multiple lookup modes by pstate and subdomain.

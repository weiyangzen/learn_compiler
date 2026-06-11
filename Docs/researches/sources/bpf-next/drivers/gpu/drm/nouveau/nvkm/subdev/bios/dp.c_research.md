# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/dp.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/dp.c`
Purpose: DisplayPort BIOS parser for per-output scripts and per-link training config. Important symbols: `nvbios_dp_table`, `nvbios_dpout_*`, `nvbios_dpcfg_*`; versions `0x20`..`0x42` have materially different layouts, and `dpcfg_match()` either computes an index or scans entries. Dependencies/integration: used by display init logic, especially `INIT_GENERIC_CONDITION` for DP flags and likely DP link training elsewhere. Risks/study: version branching is dense; the computed index formula for `>=0x30` is a key study point because bad version/header assumptions will misaddress tables.

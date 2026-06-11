# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gm20b.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gm20b.c`
- Purpose: Secure-firmware PMU path for Tegra GM20B, including ACR bootstrapping, WPR init, init-message parsing, and queue setup.
- Important symbols/deps: `gm20b_pmu_acr_*`, `gm20b_pmu_initmsg()`, `gm20b_pmu_recv()`, `gm20b_pmu_load()`; depends on `subdev/acr.h`, `nvfw/flcn.h`, `nvfw/pmu.h`, falcon cmdq/msgq helpers, and firmware blobs declared with `MODULE_FIRMWARE`.
- Integration/risk/study notes: flow is `load sig/image/desc` -> `falcon_start` with secure args -> parse init message -> initialize queues -> init WPR. Risks include strict message format assumptions, timeout-sensitive bootstrap, and TODO shutdown handling in `gm20b_pmu_fini()`.

# Research: sources/bpf-next/drivers/accel/ethosu/ethosu_drv.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/ethosu/ethosu_drv.c`
- Purpose: top-level platform DRM driver for Ethos-U NPUs, with ioctls, probe/remove, reset/resume/suspend, SRAM pool setup, and NPU info exposure.
- Key symbols/config: query/BO ioctls, `ethosu_open()/postclose()`, `ethosu_drm_driver`, `ethosu_reset()`, `ethosu_device_resume()/suspend()`, `ethosu_sram_init()`, `ethosu_probe()/remove()`.
- Dependencies/integration: uses GEM DMA helpers, DRM accel fops, runtime PM, clock bulk APIs, genalloc SRAM pool, and job scheduler setup from `ethosu_job.c`.
- Risks/study notes: reset programs memory region routing and AXI attributes directly; cmdstream BOs are forced `NO_MMAP`; runtime PM autosuspend is only 50 ms, much more aggressive than AMD XDNA.

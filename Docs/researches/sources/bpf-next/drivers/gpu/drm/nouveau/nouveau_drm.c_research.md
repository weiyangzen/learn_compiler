# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_drm.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_drm.c`
Main DRM driver entry/lifecycle implementation for Nouveau on PCI and Tegra platform devices. It defines module parameters (`config`, `debug`, `noaccel`, `modeset`, `atomic`, `runpm`), DRM file ops/ioctl dispatch, client/channel/fence initialization, probe/remove, suspend/resume/runtime PM, and driver registration.

Important symbols: `nouveau_cli_init/fini()` for per-client NVIF/MMU/VMM/scheduler setup; `nouveau_accel_init/fini()` for kernel channels, copy engine, and fences; `nouveau_drm_device_new/init/fini/del()` for object graph bring-up and teardown; and `nouveau_do_suspend()` / `nouveau_do_resume()` for coordinated PM. The ioctl table wires legacy ABI16, SVM, GEM, UVMM, and EXEC UAPIs into DRM core.

Dependencies span Linux PM/PCI/platform infrastructure, DRM core, TTM, NVIF/NVKM, Nouveau display, SVM/DMEM/UVMM, schedulers, and debugfs/hwmon/LED subsystems. Integration role is central orchestration: almost every other file here plugs into init/teardown or ioctl registration through this unit.

Risks/study notes: teardown comments explicitly admit client cleanup is not ideal for hot-unplug. Runtime PM and switcheroo interactions are delicate; many paths guard on `switch_power_state` and call `pm_runtime_*` around user entrypoints. The quirk disabling PCI PM on certain Intel bridges is an important platform workaround and explains why power-state bugs may appear outside core DRM logic.

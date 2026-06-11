# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ioc32.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ioc32.c`
Compatibility wrapper for 32-bit ioctls on 64-bit kernels. It currently defers almost everything to `drm_compat_ioctl()` for non-driver commands or `nouveau_drm_ioctl()` for driver commands; the old per-ioctl compat table is effectively disabled under `#if 0`.

Dependencies are DRM ioctl compat machinery and `nouveau_ioctl.h`. Integration role is minimal but ABI-relevant: it is the `.compat_ioctl` hook in the DRM file ops.

Study note: because the custom compat dispatch table is dead code, current compatibility behavior depends on whether generic DRM and Nouveau’s native ioctl handling are naturally layout-compatible.

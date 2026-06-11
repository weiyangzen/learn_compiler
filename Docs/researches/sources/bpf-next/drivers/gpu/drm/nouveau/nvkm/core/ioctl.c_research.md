# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/ioctl.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/ioctl.c`
Purpose: backend implementation of NVIF ioctl verbs: class enumeration, object creation/deletion, method calls, map/unmap, and path resolution. Important symbols: `nvkm_ioctl`, `nvkm_ioctl_path`, `nvkm_ioctl_new/del/mthd/map/unmap/sclass`, and `nvkm_ioctl_v0[]`. Dependencies/integration: this is the core RPC dispatcher reached from `nvif_object_ioctl()`. Risks/study notes: new-object path walks supported classes dynamically and treats return value `1` from delete specially; method/version unpacking correctness is ABI-critical.

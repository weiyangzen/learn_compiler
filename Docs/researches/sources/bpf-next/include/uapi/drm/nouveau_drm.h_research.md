# Research: sources/bpf-next/include/uapi/drm/nouveau_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/nouveau_drm.h`
- Purpose: Nouveau DRM ABI mixing older channel/pushbuf/GEM interfaces with newer VM init/bind and async exec/sync primitives for NVIDIA hardware.
- Important symbols/configuration: device metadata comes from `drm_nouveau_getparam` and `NOUVEAU_GETPARAM_*`; classic execution uses `drm_nouveau_channel_alloc`, GEM domains/tiling flags, `drm_nouveau_gem_pushbuf`, BO tables, relocs, and push segments; CPU sync uses `drm_nouveau_gem_cpu_prep/fini`.
- Important symbols/configuration: newer synchronization and VM plumbing use `drm_nouveau_sync`, `drm_nouveau_vm_init`, `drm_nouveau_vm_bind_op`, `drm_nouveau_vm_bind`, and `drm_nouveau_exec`; there is also SVM support (`drm_nouveau_svm_init/bind`) and zcull query info.
- Dependencies: includes `drm.h`; all user pointers are `__u64`; ioctl namespace is split, with legacy IDs at low numbers and GEM at `0x40+`.
- Integration role: userspace can still use legacy pushbuf submission built around channel objects and reloc patching, or adopt the newer VM_BIND/EXEC path with explicit VA mappings and sync objects. The header preserves both because Nouveau serves multiple generations and userspace stacks.
- Risks: many interfaces are marked deprecated (`SETPARAM`, notifier/gpuobj alloc, some grobj-era concepts); several subsystems coexist with overlapping purpose; SVM header fields are bit-packed and validation-sensitive; async VM_BIND semantics require explicit wait/signal sync arrays.
- Study notes: the key architectural split is “classic pushbuf” versus “explicit VM + exec.” For research, track which structs belong to which model before following flags or ioctl numbers.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_gem.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_gem.c`
Implements Nouveau GEM object lifecycle, mmap fault handling, legacy pushbuf submission, CPU prep/fini, and info queries. It bridges DRM GEM objects to Nouveau BO/TTM state and, on non-UVMM clients, manages per-client GPU VMAs.

Important pieces: `nouveau_gem_new()` allocates and initializes BO-backed GEM objects; `nouveau_gem_object_open/close()` manage per-file VMA creation/destruction; `nouveau_gem_ioctl_pushbuf()` handles the legacy submission path with validation, relocation patching, ring submission, and fence emission; `nouveau_ttm_fault()` hooks page faults through TTM.

Dependencies include TTM, DRM GEM helpers, Nouveau BO/VMM/fence/ABI16 code, and runtime PM. Integration role is dual: resource management for GEM objects and the older command-submission ABI distinct from `nouveau_exec.c`.

Risks/study notes: validation is complex and split across `validate_init`, `validate_list`, relocation application, and cleanup paths. UVMM and legacy GEM pushbuf are intentionally mutually exclusive in places (`nouveau_cli_disable_uvmm_noinit`, UVMM checks), which is central to understanding compatibility rules. User memory writes during relocation patching depend on kmap and reservation waits, so this path is important for robustness and security review.

# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vm_madvise.h

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_madvise.h`
Purpose: small public header for the madvise ioctl entry point and BO purgeable-state recomputation helper.

Important symbols/configuration: `xe_vm_madvise_ioctl()` and `xe_bo_recompute_purgeable_state()`.

Dependencies: forward declarations only; implementation lives in `xe_vm_madvise.c`.

Integration role: lets other VM/BO code call purgeable recomputation, notably when VMA mappings are destroyed or madvise changes state.

Risks: the helper name is simple, but its locking contract is non-trivial and documented in the `.c` file; callers need BO resv held and stable VMA iteration conditions.

Study notes: use this header together with `xe_vm_madvise.c`; the interface is intentionally narrow.

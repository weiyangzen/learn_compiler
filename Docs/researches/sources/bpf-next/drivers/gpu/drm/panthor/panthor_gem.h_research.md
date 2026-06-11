# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_gem.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gem.h`
- Purpose: shared GEM object/kernel-BO definitions and helper prototypes.
- Important symbols: `struct panthor_gem_object` extends `drm_gem_shmem_object` with exclusive-VM root binding, user-visible BO flags, label state, and optional debugfs metadata; `struct panthor_kernel_bo` wraps a GEM object plus VM, VA node, and kernel vmap; inline helpers cover cast, GPU VA/size lookup, and vmap/vunmap.
- Dependencies/integration: used by FW, heap, MMU, and ioctl code needing VM-bound private BOs or user GEM operations.
- Study notes: labels are protected by a mutex and may be user or kernel assigned; debugfs usage/state flag enums define the BO inspection vocabulary.

# Research: sources/bpf-next/arch/s390/kvm/gmap.h

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/gmap.h`
Declares `struct gmap`, flag meanings, public APIs, and inline wrappers that combine DAT entry exchange with prefix/VSIE invalidation side effects.

Important symbols/configuration:
- `enum gmap_flags` describes shadow/ucontrol/ownership/hugepage/storage-key/CMMA/export behaviors.
- `struct gmap` stores ASCE, parent/children topology, shadow metadata, reverse mappings, and refcount.
- Public APIs mirror the implementation in `gmap.c`.
- Inline policy helpers: `uses_skeys()`, `uses_cmm()`, `pfault_enabled()`, `is_ucontrol()`, `is_shadow()`, `owns_page_tables()`.
- Refcount lifecycle: `gmap_get()`, `gmap_put()`.
- Side-effectful swap helpers: `_gmap_ptep_xchg()`, `gmap_ptep_xchg()`, `_gmap_crstep_xchg_atomic()`, `gmap_crstep_xchg_atomic()`.
- Shadow identity helper: `gmap_is_shadow_valid()`.

Dependencies and integration role:
- Extends `dat.h` abstractions with gmap-specific policy, especially prefix invalidation and VSIE unshadow propagation.
- Used by `gaccess.c`, `faultin.c`, and `gmap.c` implementation sites that need those exchange wrappers inline.

Risks:
- Inline swap helpers are not simple wrappers; they trigger prefix unmapping, VSIE invalidation, and host dirty-page marking. Misusing raw DAT swap functions instead would bypass required side effects.
- `gmap_put()` directly disposes on refcount reaching zero, so callers must obey parent/child teardown rules.

Study notes:
- The most important material is not the struct layout but the invariants inside `_gmap_ptep_xchg()` and `_gmap_crstep_xchg_atomic()`.
- `needs_lock` variants indicate whether the caller already holds `children_lock`; that distinction matters during shadow-fault construction.

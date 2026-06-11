# Research: sources/bpf-next/drivers/edac/scrub.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/scrub.c`
- Purpose: generic EDAC scrub-control sysfs frontend, analogous to `mem_repair.c` but for memory scrubbers.
- Important symbols:
  - `enum edac_scrub_attributes` defines the exported attributes (`addr`, `size`, `enable_background`, cycle durations).
  - `EDAC_SCRUB_ATTR_SHOW/STORE` generate sysfs handlers that dispatch to `struct edac_scrub_ops`.
  - `scrub_attr_visible()` selectively exposes attributes and downgrades RW to RO when setters are absent.
  - `scrub_create_desc()` allocates one per-instance context and publishes group names like `scrub0`.
- Dependencies: `struct edac_dev_feat_ctx`, `ctx->scrub[inst]`, and `struct edac_scrub_ops` from EDAC core headers; devres/sysfs helpers.
- Integration role: `edac_scrub_get_desc()` lets client drivers attach a uniform scrub-control sysfs subtree without hand-writing attributes.
- Risks:
  - Same instance-index trust issue as `mem_repair.c`: visible code does not validate `inst` against array bounds.
  - Temporary local `dev_attr[]` is copied into devres storage, which is correct but important to notice.
- Study notes: this is infrastructure code; actual scrub semantics come from backend ops.

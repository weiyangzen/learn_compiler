# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_ptr_util.h

Source group: `group-001691-8902e8071aac`
Grouped report: `Docs/researches/groups/group-001691-8902e8071aac_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ptr_util.h`
- Purpose: pointer-bit packing/unpacking utilities and a sparse-friendly `container_of_user`.
- Important symbols: `ptr_mask_bits`, `ptr_unmask_bits`, `ptr_pack_bits`, `ptr_unpack_bits`, `page_*` variants, `ptr_inc/ptr_dec`, `ptrdiff()`, `u64_to_ptr(T, x)`, and `container_of_user`.
- Dependencies/integration: relies on kernel bit helpers, `typecheck`, `typeof_member`, `offsetof`, and `GEM_BUG_ON`; broadly reusable utility header rather than perf-specific code.
- Risks: macros assume low address bits are available for tagging and use raw integer casts; misuse on misaligned pointers or with wrong bit counts will silently corrupt values. `u64_to_ptr` is intentionally explicit about source type but still trusts the numeric value.
- Study notes: useful when reading i915 code that stores tags in pointer low bits or needs `__user` container extraction without upsetting sparse.

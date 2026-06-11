# Research: sources/bpf-next/arch/sparc/lib/M7memcpy.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/M7memcpy.S`
Core optimized M7/T7 memcpy template, with a long design comment that explains its size/alignment decision tree. Important configuration is the family of macro overrides, VIS/ASI dependencies (`visasm.h`, `asi.h`), thresholds like `SHORTCOPY=3`, `SMALL_MAX=128`, `MED_MAX/WMAX/UMAX=1024`, `ST_CHUNK=24`, and the block-init-store path using `STORE_INIT[_MRU]`; the function has small, medium, aligned-large, and unaligned-VIS branches, and user-copy variants rely on exception-target helpers such as `memcpy_retl_*`. Integration role is central: it backs `M7copy_from_user`, `M7copy_to_user`, and runtime patching. Risks are very high implementation complexity, VIS/FPU state requirements, hidden dependence on `Memcpy_utils.S`, and memcpy-only overlap semantics.

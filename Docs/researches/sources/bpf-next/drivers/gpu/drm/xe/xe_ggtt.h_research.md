# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ggtt.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ggtt.h`
Purpose: GGTT public API. Important symbols: alloc/init functions, node/BO insertion and removal, hole/dump helpers, SR-IOV helpers, lockdep helper, PTE encoding/read helpers, node address/size accessors. Dependencies/integration: the main interface layer for GGTT consumers across BO, display, virtualization, and tests. Risks/study notes: some functions assume caller-managed transactions (`struct drm_exec *exec`) or power state; header exposes both logical node operations and low-level PTE helpers.

# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/Kbuild

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/Kbuild`
- Purpose: Build manifest for NV50+ display subsystem objects.
- Important symbols/configuration: Aggregates core display files, head/base/window/cursor/overlay channel implementations, DAC/SOR/PIOR output blocks, LUT support, and optional CRC support gated by `CONFIG_DEBUG_FS`.
- Dependencies/integration: Encodes per-generation class split through file naming (`507d`, `827d`, `907d`, `917d`, `c37d`, `c57d`, `ca7d`, etc.) and determines which display engine modules are part of `nouveau-y`.
- Risks: Wrong object composition would break class dispatch or feature availability for specific GPU generations.
- Study notes: This file shows the architectural decomposition of NV50 display: core control, per-head state, per-window channels, and per-output blocks.

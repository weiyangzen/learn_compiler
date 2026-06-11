# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_common.h

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_common.h`
Purpose: shared SDMA cache-policy enums.

Important symbols/configuration: `enum sdma_utcl2_cache_read_policy` and `enum sdma_utcl2_cache_write_policy` define L2 read/write behaviors and default aliases (`NOA` for reads, `BYPASS` for writes).

Dependencies/integration: intended for SDMA packet builders and command emitters that need stable symbolic cache-policy values.

Risks/study notes: simple header, but the chosen defaults are semantic decisions that affect coherency/performance if reused broadly.

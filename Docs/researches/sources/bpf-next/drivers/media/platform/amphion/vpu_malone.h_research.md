# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_malone.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_malone.h`
- Purpose: declaration surface for Malone decoder backend operations.
- Important symbols/config: exports shared-memory init, buffer config, parameter set/update, command pack/unpack, scode insertion, frame input, readiness checks, and format enable/check helpers.
- Dependencies/integration: consumed through generic RPC iface dispatch.
- Risks/study notes: this is an internal backend contract; most callers should reach it only via `vpu_iface_ops`.

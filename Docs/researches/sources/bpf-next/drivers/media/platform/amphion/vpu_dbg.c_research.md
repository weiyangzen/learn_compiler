# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_dbg.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_dbg.c`
- Purpose: debugfs reporting and control for instances, cores, and firmware log ring buffers.
- Important symbols/config: seqfile producers `vpu_dbg_instance`, `vpu_dbg_core`, `vpu_dbg_fwlog`; file creators/removers for `instance.*`, `core.*`, `fwlog.*`; write handlers trigger `vpu_session_debug()` or core reset.
- Dependencies/integration: depends on V4L2 queue state, buffer-state helpers, per-instance debug callbacks, command flow ring, and RPC shared-memory descriptors.
- Risks/study notes: read paths inspect live queues and core state with limited synchronization beyond selected locks; firmware log consumption advances firmware-owned read pointer, so reads are destructive from a diagnostics perspective.

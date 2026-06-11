# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c`
- Purpose: NBIO v7.9 backend for multi-AID/partition-capable GPUs, with complex per-AID doorbell routing, compute/memory partition queries, BACO cleanup, and RAS interrupt scaffolding.
- Important symbols: `nbio_v7_9_funcs`, `nbio_v7_9_hdp_flush_reg`, `nbio_v7_9_ras`; special helpers include `get_compute_partition_mode()`, `get_memory_partition_mode()`, `is_nps_switch_requested()`, multi-instance `sdma_doorbell_range()`, and `init_registers()` programming `XCC_DOORBELL_FENCE`.
- Dependencies/integration: generated `nbio_7_9_0_*` headers, `amdgpu_ras.h`, `irqsrcs_nbif_7_4.h`, AID/XCC topology fields in `adev`, and global RAS IRQ registration.
- Risks/study notes: clock-gating/light-sleep/state-query functions and `query_ras_error_count()` are empty stubs; doorbell setup is dense and topology-dependent (`aid_id`, per-AID SDMA slot math, GC IP version affecting VCN range size); `get_memory_partition_mode()` returns `ffs(tmp)`, so callers must understand it is 1-based.

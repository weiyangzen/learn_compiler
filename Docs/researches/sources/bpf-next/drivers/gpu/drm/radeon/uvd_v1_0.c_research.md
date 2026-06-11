# Research: sources/bpf-next/drivers/gpu/drm/radeon/uvd_v1_0.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v1_0.c`
- Purpose: UVD v1.0 block control for early Radeon parts: ring pointers, fence emission, firmware/memory-controller setup, start/stop, ring/IB tests.
- Important symbols/configuration: `uvd_v1_0_resume()` lays out firmware/heap/stack/session memory in UVD cache windows; `uvd_v1_0_start()` performs a staged reset/boot sequence with polling on `UVD_STATUS`; `uvd_v1_0_fence_emit()` uses `UVD_GPCOM_VCPU_*` commands; semaphores are explicitly unsupported (`false`).
- Dependencies/integration: hooks into generic Radeon ring/fence/UVD infrastructure (`radeon_uvd_resume`, `radeon_ring_test`, `radeon_uvd_get_create_msg`, `radeon_set_uvd_clocks`); uses `r600d.h` register definitions.
- Risks: heavy timeout/retry logic with device-family-specific workarounds; if boot/status polling fails the block is left partially initialized; clock raising/lowering around init/test must match caller expectations.
- Study notes: compare v1.0 with v2.2/v4.2 to see how firmware layout and semaphore/fence protocols evolved.

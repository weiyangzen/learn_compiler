# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v3_1.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/uvd_v3_1.c`
- SI-era UVD 3.1 decode IP implementation: defines `amdgpu_ring_funcs`, `amdgpu_irq_src_funcs`, and `amd_ip_funcs`; key routines are `uvd_v3_1_set_dcm`, `uvd_v3_1_mc_resume`, `uvd_v3_1_fw_validate`, `uvd_v3_1_start/stop`, plus ring helpers for IB/fence/NOP/test.
- Integrates with `amdgpu_uvd_*` common helpers, legacy IRQ source `124`, `sid.h`/`uvd_3_1_*` register definitions, and DPM/clock helpers; `sw_init` creates a single `"uvd"` ring and extracts `adev->uvd.keyselect` from the loaded firmware buffer before `hw_init` validates firmware and programs semaphore timeout registers.
- Risks/study notes: firmware key parsing uses fixed offsets and opaque blob layout; clock/power gating setters and IRQ state setter are stubbed; many magic register values/timeouts make bring-up fragile and generation-specific.

# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`
- Purpose: MES `11.0` scheduler/KIQ implementation: firmware loading, ring/MQD setup, API packet submission, queue mapping/unmapping/reset, hardware resource provisioning, and legacy KIQ interaction.
- Important symbols: `mes_v11_0_ip_block`, `mes_v11_0_funcs`, `mes_v11_0_ring_funcs`, `mes_v11_0_submit_pkt_and_poll_completion()`, `mes_v11_0_set_hw_resources()`, `mes_v11_0_reset_queue_mmio()`, `mes_v11_0_load_microcode()`, `mes_v11_0_queue_init()`.
- Dependencies: firmware headers (`mes_v11_api_def.h`, `v11_structs.h`), GFX11 register headers/defaults, `soc21_grbm_select`, KIQ packet mapping hooks, WB scratch allocation, fences, BO allocation, `amdgpu_mes_init/fini`, and many GC registers.
- Integration role: implements the `amdgpu_mes_funcs` contract consumed by user queues and other MES users; creates dedicated MES and MES-KIQ rings, loads firmware into VRAM/GTT BOs, configures HW resources including VMID masks and aggregated doorbells, and transitions the driver away from direct KIQ usage once MES is active.
- Risks: `mes_v11_0_hw_fini()` is effectively empty, so teardown relies on other paths. `mes_v11_0_submit_pkt_and_poll_completion()` is central and failure-prone: it serializes on a single ring lock, uses WB scratch as a completion fence, and timeouts can wedge control flow. Some behavior is firmware-version-gated, so scheduler semantics depend heavily on `sched_version`.
- Study notes: read in layers: ring primitives, packet emit helpers, firmware/BO setup, then lifecycle. It is also the reference implementation that `mes_userqueue.c` expects on GFX11-class devices.

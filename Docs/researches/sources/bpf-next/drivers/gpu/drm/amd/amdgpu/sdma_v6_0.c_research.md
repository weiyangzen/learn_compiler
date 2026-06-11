# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c

Source group: `group-001357-88f3613f29ae`
Grouped report: `Docs/researches/groups/group-001357-88f3613f29ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
Purpose: SDMA 6.x IP block driver for GC 11 generation. It updates packet encoding, queue register model, firmware format, reset flow, RAS/user-queue support, and IRQ handling for newer hardware.

Important symbols/configuration:
- `sdma_reg_list_6_0[]`: expanded debug register dump list, now queue-oriented (`QUEUE0/1/2_*`) and with more status registers.
- `sdma_v6_0_get_reg_offset()`: two-instance register mapping with a larger HYP_DEC range.
- `sdma_v6_0_load_microcode()`: uses `sdma_firmware_header_v2_0`; supports broadcast microcode loading and separate control/context switch images.
- `sdma_v6_0_mqd_init()`: fills `struct v11_sdma_mqd`, including CSA and fence debug fields.
- `sdma_v6_0_set_ras_funcs()` and `sdma_v6_0_get_csa_info()`: hooks for RAS support and SDMA CSA sizing.
- User queue support is gated in `early_init` and `sw_init` through `amdgpu_user_queue`, firmware version checks, `userq_mes_funcs`, and `sdma_v6_0_set_userq_trap_interrupts()`.

Dependencies:
- Newer headers: `gc_11_0_0_*`, `sdma_v6_0_0_pkt_open.h`, `nbio_v4_3.h`, `v11_structs.h`, `mes_userqueue.h`, `amdgpu_userq_fence.h`.
- Uses MES queue reset path (`amdgpu_mes_reset_legacy_queue`) instead of the older SDMA reset helper.
- Firmware format changes to `sdma_firmware_header_v2_0`.

Integration role:
- Registers SDMA rings and IRQs, including a separate fence IRQ path for user queues.
- Provides buffer ops, VM PTE ops, MQD init, RAS hook, CSA sizing, and optional MES-backed user queue integration.
- `hw_init` starts engines then conditionally enables trap interrupts for user queues.

Risks:
- Several features remain stubbed or minimal: `sdma_v6_0_rlc_stop()`, `sdma_v6_0_rlc_resume()`, `sdma_v6_0_set_clockgating_state()`, `sdma_v6_0_set_powergating_state()`, `sdma_v6_0_get_clockgating_state()`, `sdma_v6_0_process_illegal_inst_irq()`.
- `sdma_v6_0_process_trap_irq()` rejects `instances > 1`, so the visible code only expects two SDMA instances.
- `sdma_v6_0_set_buffer_funcs()` unconditionally overwrites `adev->mman.buffer_funcs`, unlike older guarded assignment.
- Firmware loading defaults to broadcast mode; legacy per-instance path exists but is disabled by `use_broadcast = true`.

Study notes:
- The structural shift from `GFX_RB_*` to `QUEUE0_*` registers is the biggest interface change.
- Read `sdma_v6_0_load_microcode()`, `sdma_v6_0_mqd_init()`, and `sw_init()` together to understand firmware/runtime prerequisites for user queues.
- Reset behavior changed materially: soft reset freezes queues, asserts `TH1_RESET`, toggles `GRBM_SOFT_RESET`, then restarts the whole block.

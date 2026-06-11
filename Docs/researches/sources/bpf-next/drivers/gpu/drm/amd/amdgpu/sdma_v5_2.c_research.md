# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c

Source group: `group-001357-88f3613f29ae`
Grouped report: `Docs/researches/groups/group-001357-88f3613f29ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`
Purpose: SDMA 5.2 IP block driver for later RDNA2-era parts, extending the 5.0 pattern to up to four SDMA instances and newer VM/clock-gating behavior.

Important symbols/configuration:
- `sdma_v5_2_get_reg_offset()`: adds 4-instance mapping, including separate base for instances 2/3 and HYP_DEC offset multiplication.
- `sdma_v5_2_ring_set_wptr()`: includes a special direct-WPTR wakeup workaround for `IP_VERSION(5, 2, 1)`.
- `sdma_v5_2_ring_emit_vm_flush()`: emits explicit PTB update and VM invalidation packets rather than delegating to a helper.
- `sdma_v5_2_seq_to_irq_id()` / `sdma_v5_2_seq_to_trap_id()`: map logical instance numbers to per-engine IRQ source IDs.
- `sdma_v5_2_update_medium_grain_clock_gating()` and `_light_sleep()`: firmware-version-gated power features.
- `begin_use` / `end_use` ring hooks explicitly disable and re-enable GFXOFF around SDMA activity.

Dependencies:
- Same amdgpu core subsystems as 5.0, but with `gc_10_3_0_*` and extra IRQ source headers for SDMA2/3.
- Firmware still uses `sdma_firmware_header_v1_0`.
- VM invalidation depends on `ring->adev->vmhub[...]` and per-hub function tables.

Integration role:
- Registers rings, IRQs, VM PTE functions, MQD init, buffer ops, and IP lifecycle for ASICs using SDMA 5.2.
- Adds multi-instance IRQ registration and more dynamic per-instance configuration than 5.0.
- Supplies copy/fill primitives with larger limits (`1 << 30`).

Risks:
- `sdma_v5_2_wait_for_idle()` hardcodes polling of four instances, regardless of `adev->sdma.num_instances`.
- Compute/page queue IRQ handling remains `/* XXX */`.
- `sdma_v5_2_rlc_stop()` and `sdma_v5_2_rlc_resume()` are still stubs.
- GFXOFF comments mention SDMA 5.2.3, while the WPTR direct-write workaround is keyed on `IP_VERSION(5, 2, 1)`; worth cross-checking if debugging hangs.

Study notes:
- This file is largely a superset/evolution of 5.0; comparing `get_reg_offset`, `ring_emit_vm_flush`, and clock-gating logic against `sdma_v5_0.c` shows the main generational deltas.
- Firmware version gates are operationally important here, especially for MGCG/LS enablement and user-visible power behavior.

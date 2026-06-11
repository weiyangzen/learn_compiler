# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c

Source group: `group-001357-88f3613f29ae`
Grouped report: `Docs/researches/groups/group-001357-88f3613f29ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c`
Purpose: SDMA 5.0 IP block driver for Navi10-era ASICs. It owns firmware loading, ring bring-up, IB emission, VM PTE updates, interrupt wiring, queue reset/preemption, clock-gating hooks, and debug state dumping for two SDMA instances.

Important symbols/configuration:
- `sdma_reg_list_5_0[]`: register snapshot list used by dump/print IP state paths.
- `golden_settings_*`: per-IP-version register programming tables, selected in `sdma_v5_0_init_golden_registers()`.
- `sdma_v5_0_get_reg_offset()`: central instance-aware register translation, with special handling for HYP_DEC ranges.
- `sdma_v5_0_ring_funcs`, `sdma_v5_0_buffer_funcs`, `sdma_v5_0_vm_pte_funcs`, `sdma_v5_0_ip_funcs`: integration points into generic amdgpu ring/buffer/VM/IP frameworks.
- Firmware declarations via `MODULE_FIRMWARE(...)` and firmware loading through `sdma_v5_0_init_microcode()` / `sdma_v5_0_load_microcode()`.

Dependencies:
- Core amdgpu abstractions: `amdgpu_ring`, `amdgpu_ib`, `amdgpu_irq_add_id`, VM helpers, fence helpers, sysfs reset-mask helpers.
- SoC register headers and packet encoders: `gc_10_1_0_*`, `navi10_sdma_pkt_open.h`, `soc15_common.h`, `nbio_v2_3.h`.
- Firmware structs: `sdma_firmware_header_v1_0`.

Integration role:
- `early_init` loads firmware metadata and installs ring/buffer/IRQ/MQD/VM helpers.
- `sw_init` creates per-instance rings, IRQ IDs, reset support, and IP dump storage.
- `hw_init` applies golden registers then starts engines; `hw_fini` disables context switching and halts engines.
- Ring emission helpers implement copy/fill/fence/flush/VM update packets used by TTM, schedulers, and VM management.

Risks:
- `sdma_v5_0_enable()` computes `inst_mask = GENMASK(...)` but passes `1 << inst_mask` into `sdma_v5_0_gfx_stop()`, which looks inconsistent with mask semantics and may stop the wrong instances.
- Several paths are stubs or partial: `sdma_v5_0_rlc_stop()`, `sdma_v5_0_rlc_resume()`, `sdma_v5_0_soft_reset()`, `sdma_v5_0_process_illegal_inst_irq()`.
- `sdma_v5_0_wait_for_idle()` unconditionally polls instance 0 and 1 rather than `num_instances`.
- Many SR-IOV branches bypass register writes; behavior depends heavily on virtualization mode.

Study notes:
- The core lifecycle is `early_init -> sw_init -> hw_init/start -> ring test`.
- Ring pointers are stored in bytes in hardware but exposed as dword indices in software (`>> 2`, `<< 2` conversions everywhere).
- Queue reset/preemption logic is worth reading with `sdma_v5_0_gfx_resume_instance()`, `sdma_v5_0_stop_queue()`, and `sdma_v5_0_ring_preempt_ib()` together.

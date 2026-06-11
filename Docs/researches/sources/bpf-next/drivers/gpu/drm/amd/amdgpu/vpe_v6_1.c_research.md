# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c`

- Purpose: implementation of AMDGPU VPE 6.1 support, covering firmware loading, register layout setup, ring bring-up/teardown, collaborate mode, and trap IRQ handling.
- Important symbols: `vpe_v6_1_get_reg_offset` computes per-instance MMIO offsets; `vpe_v6_1_halt`, `vpe_v6_1_set_collaborate_mode`, and `vpe_v6_1_load_microcode` manage firmware state; `vpe_v6_1_ring_start` and `vpe_v_6_1_ring_stop` program/reset the hardware queue; `vpe_v6_1_set_trap_irq_state` and `vpe_v6_1_process_trap_irq` wire interrupts; `vpe_v6_1_set_regs` fills the `amdgpu_vpe` register map; `vpe_v6_1_set_funcs` publishes the function tables.
- Dependencies/config: depends on AMDGPU firmware loading, `amdgpu_vpe` core helpers, SOC21 IRQ IDs, VPE register offset/sh-mask headers, NBIO doorbell programming, PSP firmware-loading path, and `amdgpu_ip_version` special casing for `IP_VERSION(6, 1, 1)`.
- Integration role: this is the generation-specific backend behind generic VPE infrastructure. It binds `struct vpe_funcs`, installs trap IRQ callbacks, loads the correct firmware blob, and exposes the queue registers used by higher-level scheduling/fence code.
- Risks: there is duplicated version branching for `6.1.1` registers, so future stepping additions may be missed; ring bring-up assumes per-instance doorbell spacing of `+ i*4`; microcode loading has two execution models (PSP vs direct MMIO) with different state handling; failures during queue reset or ring test leave the scheduler path sensitive.
- Study notes: follow the control flow in this order: `vpe_v6_1_set_funcs` -> `set_regs/irq_init` -> `load_microcode` -> `ring_start`. The direct-load path is the most hardware-facing part of the file.

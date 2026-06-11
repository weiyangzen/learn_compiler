# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_0.c

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_0.c`
- Purpose: Interrupt Handler (IH) IP block implementation for OSSSYS/IH 6.0, covering ring setup, enable/disable, pointer handling, self-interrupt processing, and power/clock-gating hooks.
- Important symbols/config: `MAX_REARM_RETRY`; ring register offset setup in `ih_v6_0_init_register_offset`; ring control helpers `ih_v6_0_rb_cntl`, `ih_v6_0_doorbell_rptr`; lifecycle hooks `*_early_init`, `*_sw_init`, `*_hw_init`, `*_hw_fini`; exported block `ih_v6_0_ip_block` and function table `ih_v6_0_funcs`.
- Dependencies/integration: depends on core amdgpu IRQ/IH infrastructure (`amdgpu_ih_ring_init`, `amdgpu_irq_init`, `amdgpu_ih_decode_iv_*`), SOC15 register access macros, NBIO callbacks, and PSP register programming for SR-IOV indirect register access. Integrates as the `AMD_IP_BLOCK_TYPE_IH` implementation.
- Risks: overflow recovery in `ih_v6_0_get_wptr` advances `rptr` by 32 entries and may drop interrupts by design; SR-IOV paths can fail with `-ETIMEDOUT`; ring1 special handling (`RB_FULL_DRAIN_ENABLE`, self-IV forced wptr updates) is easy to regress.
- Study notes: main execution path is `sw_init -> init offsets/rings -> hw_init -> ih_v6_0_irq_init`; ring0 vs ring1 differences matter, especially `ENABLE_INTR`, writeback address programming, and self-interrupt scheduling via `ih_v6_0_self_irq`.

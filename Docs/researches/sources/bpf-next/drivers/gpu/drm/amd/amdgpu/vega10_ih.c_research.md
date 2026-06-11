# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_ih.c

Source group: `group-001365-fee8b046f161`
Grouped report: `Docs/researches/groups/group-001365-fee8b046f161_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_ih.c`
- Purpose: interrupt handler (IH) ring controller implementation for Vega10-class hardware, covering ring register offsets, ring enable/disable, doorbells, overflow handling, self-IRQ dispatch, and IP block registration.
- Important symbols/config:
  - `vega10_ih_init_register_offset`: fills `struct amdgpu_ih_regs` for ring0/1/2 using `SOC15_REG_OFFSET`.
  - `vega10_ih_toggle_ring_interrupts` and `_toggle_interrupts`: enable/disable RBs, with PSP programming in SR-IOV.
  - `vega10_ih_rb_cntl` and `vega10_ih_doorbell_rptr`: compose hardware register fields for ring setup.
  - `vega10_ih_enable_ring`, `vega10_ih_irq_init`, `vega10_ih_irq_disable`.
  - `vega10_ih_get_wptr` / `set_rptr`: core producer/consumer pointer maintenance and overflow recovery.
  - `vega10_ih_self_irq`: schedules work for ring1/ring2 when ring0 reports a WPTR update IV.
- Dependencies:
  - Uses generic AMDGPU IH infrastructure (`amdgpu_ih_ring_init`, `amdgpu_irq_init`, decode helpers).
  - Depends on `OSSSYS` register headers and `soc15_common.h`.
  - Integrates with NBIO doorbell configuration and PSP register programming for VFs.
- Integration role:
  - Registers `vega10_ih_ip_block` and binds `adev->irq.ih_funcs`.
  - Allocates three hardware IH rings plus the software ring, configures doorbells, and exposes clock-gating control.
- Risks:
  - `is_idle`, `wait_for_idle`, and `soft_reset` are TODO-style stubs, so IP-framework hooks are incomplete.
  - Overflow recovery advances `rptr` by 32 entries heuristically; it is defensive, not lossless.
  - Only ring0 supports writeback memory; other rings fall back to register reads.
- Study notes:
  - The main state lives in `adev->irq.{ih,ih1,ih2,ih_soft}` plus per-ring `ih_regs`.
  - SR-IOV support is mixed in at register-programming points rather than abstracted into a separate backend.

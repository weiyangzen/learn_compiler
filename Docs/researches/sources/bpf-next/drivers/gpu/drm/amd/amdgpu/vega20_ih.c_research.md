# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega20_ih.c

Source group: `group-001366-0c97df607f7a`
Grouped report: `Docs/researches/groups/group-001366-0c97df607f7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega20_ih.c`
Purpose: Vega20 interrupt handler (IH) backend for amdgpu. It wires IH rings into the AMD IP lifecycle, programs ring registers/doorbells, enables retry CAM, handles overflow/rearm behavior, and exposes `amdgpu_ih_funcs`.

Important symbols/configuration: `vega20_ih_init_register_offset()` maps ring0/1/2 register offsets into `amdgpu_ih_regs`. `vega20_ih_toggle_ring_interrupts()` and `vega20_ih_enable_ring()` do the core register programming, including `IH_RB_CNTL`, writeback, doorbells, and SR-IOV PSP-mediated register writes. `vega20_ih_rb_cntl()` derives ring control bits from ring size and addressing mode. `vega20_ih_irq_init()` is the main bring-up path: disables rings, lets NBIO program IH control, applies ASIC/version-specific `IH_CHICKEN` handling, enables retry CAM doorbells, then re-enables interrupts. `vega20_ih_get_wptr()` is the key runtime path for reading write pointers and recovering from `RB_OVERFLOW`. `vega20_ih_set_rptr()` writes the consumer pointer, optionally through doorbells, with `vega20_ih_irq_rearm()` retrying lost VF doorbells. `vega20_ih_self_irq()` schedules work for ring1/ring2 self-interrupts.

Dependencies: Linux PCI helpers plus core amdgpu IH/SOC15 infrastructure, register headers from `osssys_4_2_0_*`, NBIO callbacks, PSP register programming, workqueues, and AMD IP block registration. It depends heavily on macros like `RREG32*`, `WREG32*`, `REG_SET_FIELD`, and `SOC15_REG_OFFSET`.

Integration role: this is the Vega20-specific implementation behind generic amdgpu IRQ/IH abstractions. `vega20_ih_ip_funcs`, `vega20_ih_funcs`, and `vega20_ih_ip_block` register it into probe, suspend/resume, and IRQ decode paths.

Risks: there are many ASIC/version forks (`4.2.1`, several `4.4.x`, APU special case, SR-IOV paths), so behavior is easy to regress for one SKU while fixing another. Overflow recovery advances `rptr` by 32 entries and clears hardware flags, which is pragmatic but can skip data. Ring2 is conditionally absent on some IP versions. Idle/wait/reset hooks are stubbed, so this block has incomplete recovery support. Study the lifecycle in order: `early_init -> sw_init -> hw_init -> get_wptr/set_rptr -> hw_fini`.

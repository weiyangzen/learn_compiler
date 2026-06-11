# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cz_ih.c

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cz_ih.c`
- Purpose: implements the Carrizo interrupt handler (IH) IP block: ring setup, enable/disable, read/write pointer handling, interrupt-vector decode, power/reset hooks, and IP block registration.
- Important symbols/config: core routines are `cz_ih_irq_init`, `cz_ih_enable_interrupts`, `cz_ih_disable_interrupts`, `cz_ih_get_wptr`, `cz_ih_decode_iv`, and `cz_ih_set_rptr`. `cz_ih_sw_init` allocates the main IH ring at `64 * 1024` bytes and a software ring at `IH_SW_RING_SIZE`; `cz_ih_ip_funcs`, `cz_ih_funcs`, and `cz_ih_ip_block` publish the implementation into AMDGPU’s IP-block framework.
- Dependencies: uses AMDGPU core types/helpers from `amdgpu.h` and `amdgpu_ih.h`, PCI via `pci_set_master`, register access macros `RREG32`/`WREG32`, bitfield helpers `REG_SET_FIELD`/`REG_GET_FIELD`, and MMIO register definitions from `oss_3_0_1_*` and `bif_5_1_*` headers.
- Integration role: `cz_ih_early_init` adds the IRQ domain and installs `adev->irq.ih_funcs`; `sw_init` and `hw_init` bind the ring buffers and program hardware; suspend/resume map directly to `hw_fini`/`hw_init`. This file is the generation-specific backend behind generic AMDGPU IRQ processing.
- Risks: `cz_ih_decode_iv` assumes a fixed 4-DW legacy IV layout and hardcoded field extraction; format changes would require code changes. Overflow handling intentionally advances `rptr` to `(wptr + 16) & ptr_mask`, dropping overwritten entries to recover. `cz_ih_set_clockgating_state` and `cz_ih_set_powergating_state` are TODO stubs. Error unwinding in `cz_ih_sw_init` is minimal if a later init step fails after an earlier ring was created.
- Study notes: ring pointers are byte offsets, not dword indices; the decoder converts with `ih->rptr >> 2` and advances by `16`. Writeback uses `IH_RB_WPTR_ADDR_LO/HI`; the high address is masked to 8 bits. The MSI path sets `IH_CNTL.RPTR_REARM`.

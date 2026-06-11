# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_ih.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_ih.c`
Purpose: implements the SI interrupt handler (IH) ring: ring setup, enable/disable, wptr/rptr handling, interrupt-vector decoding, IP lifecycle, and simple soft reset.  
Important symbols/configuration: `si_ih_enable_interrupts()`, `si_ih_irq_init()`, `si_ih_get_wptr()`, `si_ih_decode_iv()`, `si_ih_ip_funcs`, and `si_ih_funcs`; vectors are decoded as 4 dwords with `client_id = AMDGPU_IRQ_CLIENTID_LEGACY`.  
Dependencies/integration role: registered as `si_ih_ip_block`, depends on `amdgpu_ih_ring_init()`, `amdgpu_irq_init()`, PCI bus mastering, and SI register definitions from `sid.h`/OSS headers.  
Risks/study notes: overflow handling advances `rptr` by 16 bytes and clears the hardware overflow bit, so debugging lost interrupts requires understanding that recovery path; decode logic is fixed-format and only fills a subset of `amdgpu_iv_entry`.

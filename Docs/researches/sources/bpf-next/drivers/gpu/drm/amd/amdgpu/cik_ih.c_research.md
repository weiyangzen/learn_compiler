# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_ih.c

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik_ih.c`
- Purpose: interrupt handler (IH) IP block implementation for CIK, including ring-buffer setup, enable/disable paths, vector decoding, idle/reset handling, and IP registration.
- Important symbols/configuration: `cik_ih_irq_init` allocates/configures the hardware ring via `mmIH_*` registers and sets writeback addresses; `cik_ih_get_wptr` handles overflow recovery by advancing `rptr` to `(wptr + 16)` and toggling `WPTR_OVERFLOW_CLEAR`; `cik_ih_decode_iv` decodes 128-bit legacy IV entries into `amdgpu_iv_entry`; `cik_ih_funcs` plugs into the generic IRQ framework.
- Dependencies: depends on generic AMDGPU IH/IRQ domain helpers, PCI bus mastering, and register definitions from BIF/OSS headers.
- Integration role: supplies the CIK `AMD_IP_BLOCK_TYPE_IH` block and the per-device `adev->irq.ih_funcs` implementation used by the common IRQ processing path.
- Risks: overflow handling intentionally skips overwritten vectors, so events can be lost under interrupt storms; decode logic hardcodes legacy client format and only extracts a subset of fields; hardware enablement differs depending on MSI availability because `IH_CNTL__RPTR_REARM_MASK` is conditional.
- Study notes: the critical state machine is init -> enable -> fetch/decode -> set_rptr. Follow `adev->irq.ih` fields (`ring`, `rptr`, `wptr_cpu`, `wptr_addr`) to understand data flow.

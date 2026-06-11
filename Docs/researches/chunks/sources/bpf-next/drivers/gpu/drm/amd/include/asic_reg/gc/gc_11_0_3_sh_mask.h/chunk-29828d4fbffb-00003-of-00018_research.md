## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 11.0.3. It defines `__SHIFT` and `_MASK` macros for hardware register fields, mainly SDMA, GRBM, CP, and PA blocks. There is no executable logic here; its purpose is to let driver code construct, update, and decode 32-bit MMIO register values without hardcoding bit positions.

Important visible register groups:

- `SDMA1_QUEUE7_*`: queue 7 doorbell, CSA address, scheduling, preemption, AQL, write-pointer polling, and mid-command save/restore fields.
- `SDMA0_*` / `SDMA1_*` hypdec blocks: microcode address/data, VM context, active function ID, virtual reset, context register type masks, public register type masks, and F32 control.
- `SDMA0_PERFCNT_*`, `SDMA1_PERFCNT_*`, `SDMA*_PERFCOUNTER*`: performance counter configuration, selection, result control, and low/high counter readback fields.
- `GRBM_*`: graphics register bus manager status, soft reset, read/write error reporting, trap registers, power control, scratch registers, invalid pipe diagnostics, and per-SE busy status.
- `CP_*`: command processor CPC/CPF/CP status, busy/stalled diagnostics, ring/read pointer state, queue/ROQ thresholds, command indexed access, interrupt debug status, and private violation address fields.
- `VGT_*` and `IA_UTCL1_STATUS_2`: beginning of PA/VGT/IA status and FIFO depth definitions.

Dependencies are implicit preprocessor consumers in AMDGPU kernel code. These macros are typically paired with register offset headers and helper macros that apply masks/shifts for `RREG32`/`WREG32` style access. This file alone does not define register addresses, types, accessors, or validation.

Integration role: it is ABI/binary-tooling relevant because the numeric masks encode the hardware register layout. Driver initialization, reset paths, VM handling, SDMA queue management, debugging, perf counter collection, and hang diagnostics may depend on these constants matching silicon documentation exactly.

Risks:

- Constants are hand- or generator-derived hardware truth; incorrect masks/shifts can silently program wrong bits.
- Many fields are duplicated between `SDMA0` and `SDMA1`; copy/paste or generation drift would be hard to detect by compilation alone.
- Several masks cover reserved bits, e.g. `RESERVED*`; driver code should avoid writing reserved fields unless required by hardware docs.
- Full-width masks use `0xFFFFFFFFL`; consumers should be careful with signedness and integer width when combining values.
- The chunk begins and ends mid-file, so include guards, generation metadata, adjacent register definitions, and any naming context are not visible.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To set a field, shift the value by `SHIFT` and mask with `MASK`; to decode, mask then shift back. The GRBM and CP status fields are especially useful for learning GPU hang/debug paths, while SDMA queue fields show how ring buffers, doorbells, VM context, preemption, and AQL controls are represented at the register level.

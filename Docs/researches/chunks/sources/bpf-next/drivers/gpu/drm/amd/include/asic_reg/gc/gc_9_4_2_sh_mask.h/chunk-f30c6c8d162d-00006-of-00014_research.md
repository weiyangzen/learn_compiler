## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.4.2. It defines `#define` constants for register field shifts and masks, using the consistent pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible range is data-only C preprocessor configuration: no functions, structs, includes, or executable logic.

Important visible register groups:

- Color buffer render target state: `CB_COLOR5_*`, `CB_COLOR6_*`, `CB_COLOR7_*` cover base addresses, view dimensions, format info, DCC compression control, CMASK/FMASK/DCC metadata bases, clear words, swizzle modes, sample counts, resource type, alignment flags, and blend/DCC options.
- Command processor / graphics UDEC block: many `CP_*` definitions cover EOP done addresses/data, fences, stream-out counters, pipe stats, scratch registers, append/atomic/GDS atomic state, DMA controls, coherency ranges/actions, indirect buffer state, completion status, predication, indirect draw/dispatch addresses, index base/type, and sample status.
- Pipeline and shader-visible graphics controls: `VGT_*`, `IA_*`, `PA_SC_*`, `SQ_THREAD_TRACE_*`, `SQC_*`, `SPI_*`, and `DB_*` define primitive/index configuration, tessellation/offchip parameters, thread trace setup/status, cache operations, shader processor configuration, occlusion/Z-pass counters, and screen/trap/stipple state.
- GRBM block: `GRBM_*` exposes global graphics register bus manager status, soft reset, read/write error reporting, power control, trap registers, scratch registers, fence ranges, graphics index/control selection, and per-SE busy/clean status.
- Hypervisor / virtualization / RLC IOV block: `CP_HYP_*`, `RLC_GPU_IOV_*`, `GRBM_*_SR_*`, and `RLC_HYP_SEMAPHORE_*` define microcode address/data ports, virtual function enable/masks/status, scheduler/config registers, interrupt control, doorbell status, SDMA preempt/save/restore status, virtual reset requests, and timer/semaphore controls.
- GDS block: `GDS_*` defines read/write/burst access, atomics, GWS resource tracking, ordered append counters, and OA ring/counter controls.

Dependencies are implicit rather than explicit in this visible chunk. The file provides constants meant to be consumed by AMD GPU driver code that constructs, decodes, or tests MMIO/register values. Address comments such as `// addressBlock: gc_gfxudec`, `gc_grbmdec`, `gc_hypdec`, and `gc_padec` group related hardware blocks, but this chunk does not define register addresses themselves.

Integration role: this header is ABI/binary-tooling-relevant because the masks and shifts encode the hardware register layout. Callers can combine values with shifts and masks to program fields such as cache policy, DMA byte counts, coherency actions, render-target metadata, command processor fences, thread trace capture, GRBM reset/status, and SR-IOV state. A wrong constant here would silently write or interpret the wrong hardware bits.

Risks and sharp edges:

- The chunk begins mid-definition and ends mid-`WD_CNTL_STATUS`, so this is not a complete file view.
- Constants are pure preprocessor macros with no type checking or range validation.
- Many masks occupy high bits, including `0x80000000L`; the `L` suffix may be signed depending on platform width, so users need care when mixing with signed arithmetic.
- Reserved and obsolete fields are still named, for example `OBSOLETE`, `RESERVED`, and `UNUSED`; writing nonzero values to such fields may be hardware-sensitive.
- Several repeated register families differ only by index, such as `CB_COLOR5/6/7` and `RLC_GPU_IOV_SDMA0..7_STATUS`; copy/paste edits would be high risk.
- There is a visible typo-like field name `CP_SAMPLE_STATUS__Z_PASS_ACITVE`, which consumers must use exactly if referencing the macro.

Study notes: read these definitions as a register-layout map, not as driver behavior. For any register, pair `*_SHIFT` with `*_MASK`: mask isolates the bitfield and shift gives its low bit. Address block comments help locate the hardware subsystem. For render targets, focus on `CB_COLORn_INFO`, `ATTRIB`, and `DCC_CONTROL`; for synchronization and memory operations, focus on `CP_*_ADDR_*`, `CP_COHER_*`, and `CP_DMA_*`; for diagnostics, focus on `GRBM_STATUS*`, `GRBM_READ_ERROR*`, `GRBM_WRITE_ERROR`, and `SQ_THREAD_TRACE_STATUS`.

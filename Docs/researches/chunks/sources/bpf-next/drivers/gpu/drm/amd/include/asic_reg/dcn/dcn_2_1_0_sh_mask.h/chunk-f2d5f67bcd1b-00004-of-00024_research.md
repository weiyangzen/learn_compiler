## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 2.1.0 display hardware. It does not implement logic; it defines `__SHIFT` and `__MASK` macros for packing/unpacking MMIO register fields. The visible portion covers several hardware domains: Azalia/HDA audio (`AZ*`, `AZF0*`), display performance monitors (`DC_PERFMON5/6/7`), DCHUBBUB memory/VM/arbitration blocks, HUBP/HUBPREQ/HUBPRET pipeline blocks, and cursor control.

Important symbols/configuration:
- Naming is systematic: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`.
- `addressBlock:` comments partition the file by hardware IP block and are the main navigation aid.
- Repeated families indicate replicated hardware instances:
  - Audio streams/endpoints: `AZF0STREAM7..15`, `AZF0ENDPOINT0..7`, `AZF0INPUTENDPOINT0..7`.
  - Perf counters: `DC_PERFMON5`, `DC_PERFMON6`, and the start of `DC_PERFMON7`, each exposing counter control/state/value registers.
  - VM contexts: `DCN_VM_CONTEXT0..15_*` all share the same page-table base/start/end layout.
  - Pipeline 0 blocks: `HUBP0_*`, `HUBPREQ0_*`, `HUBPRET0_*`, `CURSOR0_0_*`.
- The fields expose hardware policy knobs, not software abstractions:
  - Audio DMA, DTO, CRC, power gating, stream/endpoint register access.
  - DCHUBBUB urgency watermarks, self-refresh/DRAM clock-change thresholds, timeout detection, VM fault reporting.
  - HUBP/HUBPREQ tiling, viewport, chunk/meta/PTE delivery timing, flip control, TTU/QoS, VM aperture/TLB settings.
  - Cursor surface address/size/position and DMDATA sideband transport.

Dependencies and integration role:
- This header depends on consumers knowing the corresponding register addresses from companion ASIC register-offset headers; by itself it only describes field layout.
- It is meant for low-level driver code that assembles register values with masks/shifts and reads status fields back from hardware.
- Because these constants encode exact bit positions, they are ABI/binary-tooling relevant for the kernel’s hardware programming path: any mismatch changes the bits written to the device.

Risks:
- The file is highly repetitive; copy/paste or generation mistakes would be hard to spot manually.
- Several blocks differ only by instance number, so using the wrong instance macro is an easy integration bug.
- Bitfields control power, VM, QoS, DMA snooping, and fault handling; incorrect values can cause hangs, underruns, bad memory access, or silent misconfiguration.
- This chunk is partial and ends mid-definition (`DC_PERFMON7...`), so local reasoning about completeness is unsafe.
- The first visible token, `STREAM_REG_INDEX__SHIFT 0x0`, appears truncated compared with the normal `#define` pattern, which suggests the chunk starts mid-file/mid-line.

Study notes:
- Read by `addressBlock` first; each block corresponds to one hardware subsystem.
- For understanding behavior, the most informative groups here are:
  - `DCHUBBUB_ARB_*` and `DCHUBBUB_TIMEOUT_*` for memory arbitration/timing.
  - `DCN_VM_*` for display VM setup and fault reporting.
  - `HUBP0_*` + `HUBPREQ0_*` for surface fetch, tiling, paging, prefetch, and flip timing.
  - `AZALIA_*` and `AZF0*` for display-audio transport/control.
- The repeated `SHIFT/MASK` pairs strongly suggest this file is auto-generated from hardware register specs; treat manual edits as high-risk unless regeneration rules are known.

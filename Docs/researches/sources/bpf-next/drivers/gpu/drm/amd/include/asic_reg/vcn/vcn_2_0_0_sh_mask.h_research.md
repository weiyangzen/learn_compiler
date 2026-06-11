# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h/chunk-02998fe1f910-00001-of-00002_research.md` |
| 2 | 262144-392019 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h/chunk-02998fe1f910-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-02998fe1f910-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h`

This is an AMDGPU hardware register field header for VCN 2.0.0. It contains preprocessor constants defining bit shifts and masks for registers in VCN/UVD/JPEG-related address blocks. The file is generated-style MMIO metadata: no functions, structs, includes, or runtime logic are visible in this chunk.

Important symbol pattern: each register field is represented as:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible register groups cover:

- `uvd0_mmsch_dec`: MMSCH firmware/SRAM access, scheduler control, interrupts, VF/VMID state, GPUIOV command/status blocks, mailbox, scratch, VFID FIFO, VM busy state.
- `uvd0_jpegnpdec`: JPEG decode control, ring buffer base/read/write pointers, interrupts, pitch, tiling/address config for GFX8/GFX10, GPCOM command/data, soft reset.
- `uvd0_uvd_jpeg_enc_dec` and `uvd0_uvd_jpeg_enc_sclk_dec`: JPEG encode interrupts, engine control, encode status, luma/chroma base addresses, tiling config, clock gating, soft reset.
- `uvd0_uvd_jrbc_dec` and `uvd0_uvd_jrbc_enc_dec`: JPEG ring-buffer controller fields for decode/encode, including RB/IB pointers, buffer status, conditional read timers, traps, timeouts, preemption fence data.
- `uvd0_uvd_jmi_dec`: JPEG memory interface controls, VMID assignment, 64-bit BAR low/high address fields, endian/swap controls, perfmon counters.
- `uvd0_uvd_jpeg_common_dec` and `uvd0_uvd_jpeg_common_sclk_dec`: shared JPEG reset status, system interrupt routing, master interrupt control, interrupt handler metadata, arbitration drop bits, clock gating, memory power controls, perf counters.
- `uvd0_uvd_pg_dec`: power-gating FSM config/status, UVD/JPEG power state, DPG LMA access, pause/ack bits, scratch registers, page fault status, address config, counters/TSC.
- `uvd0_uvddec`: general UVD decode controls, ring buffer 3 registers, arbiter control, latency/perf counters, clock-gating controls/status, VCPU/system interrupt enable/status/ack, VMID and LMI controls.

Dependencies are implicit: this header is meant to be paired with register offset headers and AMDGPU register access helpers/macros elsewhere. The constants are hardware ABI: driver code can compose register values by shifting field values and masking them before MMIO writes, or decode register reads with the masks.

Integration role: this file provides the bit layout contract between the AMDGPU VCN/JPEG driver paths and the VCN 2.0.0 hardware block. It is especially relevant for firmware loading/control (`MMSCH_UCODE_*`), ring submission (`*_RB_*`, `*_IB_*`), VMID setup, interrupt handling, clock/power gating, reset sequencing, page-fault handling, tiling/address mode setup, and JPEG encode/decode preemption.

Risks:

- Any incorrect mask/shift corrupts hardware register programming and may cause hangs, missed interrupts, bad DMA addressing, or broken power/reset sequencing.
- Several fields control 64-bit BAR address halves; callers must write low/high halves consistently and respect alignment implied by masks such as `*_BASE_LO_MASK 0xFFFFFFC0L`.
- Ring pointer/size fields commonly start at shift `0x4`, so byte-vs-DW interpretation mistakes are likely in callers.
- Interrupt enable/status/ack registers share similar names but different semantics; using a status mask on an ack or enable path may silently mis-handle interrupts.
- The visible chunk ends mid-definition at `UVD_LMI_SWAP_CNTL__RB_WR_MC_SWAP_MASK`, so this is a partial file view and later masks/registers are unavailable here.

Study notes:

- Treat this as register schema, not algorithmic code.
- Group study by address block comments; they are the best map of hardware sub-units.
- For usage research, search for exact macro prefixes such as `UVD_JPEG_INT_EN__`, `JPEG_SYS_INT_STATUS__`, `UVD_LMI_SWAP_CNTL__`, and `MMSCH_GPUIOV_CMD_CONTROL_`.
- Pay attention to repeated decode/encode symmetry: many `UVD_JRBC_*` fields have `UVD_JRBC_ENC_*` counterparts with matching layouts.

### Chunk 2: `chunk-02998fe1f910-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_0_0_sh_mask.h`

Purpose: this chunk is a generated-style AMD VCN 2.0.0 register bitfield header. It defines `_SHIFT` and `_MASK` constants for UVD/VCN hardware registers, allowing driver code to construct, update, and decode memory-mapped register values without hard-coded bit arithmetic.

Important symbols/configuration:
- Memory interface and byte-swap fields: `UVD_LMI_SWAP_CNTL__*`, `UVD_MP_SWAP_CNTL__MP_REF*_MC_SWAP_*`.
- MPC/cache/performance fields: `UVD_MPC_*`, including luma/chroma counters, replacement policy, pitch, mux/ALU setup, and perf latency counters.
- VCPU control and memory mappings: `UVD_VCPU_CNTL__*`, `UVD_VCPU_CACHE_OFFSET*`, `UVD_VCPU_CACHE_SIZE*`, `UVD_VCPU_NONCACHE_*`, and many `*_64BIT_BAR_LOW/HIGH` definitions.
- Ring buffer command infrastructure: `UVD_RBC_*`, `UVD_RB_*`, `UVD_OUT_RB_*`, including base addresses, read/write pointers, buffer sizes, VMIDs, polling, and CAM access.
- Job/status/semaphore controls: `UVD_JOB_START`, `UVD_JOB_DONE`, `UVD_STATUS`, `UVD_SEMA_*`.
- Context-switch/control path: `UVD_CXW_*`, `UVD_STOP_CONTEXT`, context IDs, save/scan areas, and related event/interrupt bits.
- Clock/reset controls: `UVD_SOFT_RESET__*`, `UVD_SUVD_CGC_GATE__*`, `UVD_SUVD_CGC_STATUS__*`, `UVD_SUVD_CGC_CTRL__*`, `UVD_MMSCH_SOFT_RESET__*`.
- Encode/decode pipeline status: `MDM_DMA_*`, `MDM_ENC_PIPE_BUSY__*`, `MDM_WIG_PIPE_BUSY__*`, `UVD_ENC_PIPE_BUSY__*`.
- Scratch and indirect access registers: `UVD_GP_SCRATCH8` through `UVD_GP_SCRATCH23`, `UVD_ENC_REG_INDEX`, `UVD_ENC_REG_DATA`.
- Address block markers visible in comments: `uvd0_uvdnpdec` and `uvd0_uvdnp2dec`.

Dependencies: this file fragment contains only preprocessor constants and no includes, functions, structs, or executable code. Its practical dependency is the register-address companion header or driver code that uses these masks with MMIO read/write helpers. The trailing `#endif` shows this is the end of a guarded header, but the guard name is outside the provided chunk.

Integration role: driver implementation can use these macros to pack register fields, mask status bits, configure VCN/UVD rings, program VCPU cache BARs, control reset/clock gating, and inspect pipeline busy state. The naming convention pairs each register field with a bit shift and mask, which is typical for generated ASIC register headers consumed by AMDGPU register programming code.

Risks:
- Bit masks are hardware ABI: an incorrect value can break firmware communication, ring setup, reset sequencing, semaphore behavior, or memory address programming.
- Many address fields are aligned by masked low bits, such as `*_BASE_LO` using shift `0x6` and mask `0xFFFFFFC0L`; callers must preserve alignment expectations.
- Several fields cover full 32-bit values with `0xFFFFFFFFL`; signedness or width assumptions in consuming code matter.
- The chunk begins mid-file, so preceding definitions, include guards, register address definitions, and possible naming context are unavailable.

Study notes:
- Treat these macros as data-sheet-derived constants, not logic.
- Look for usage sites that combine `FIELD << _SHIFT` with `_MASK`, especially around ring buffer setup, VCPU cache programming, reset, and clock-gating paths.
- The split `LOW/HIGH` BAR definitions indicate 64-bit GPU/physical address programming through two 32-bit registers.
- `UVD_STATUS`, `*_BUSY`, and `*_CGC_STATUS` are likely useful when studying bring-up, hang diagnosis, and idle/wait loops.

# Chunk Research: chunk_b23cf5ba12c6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h`  
Line range: 2545-3660

## Scope And Purpose

This chunk is the tail of the generated VCN 2.5 register field mask/shift header for AMD video hardware. It exports C preprocessor constants that describe bit positions and masks for UVD/VCN decode, command submission, LMI memory-interface, microcontroller, media DMA, and RAS status/control registers.

The range begins in the middle of the `UVD_RB_ARB_CTRL` mask group and ends at the file's `#endif`. It contains only comments and `#define` constants; there are no functions, structs, enums, runtime branches, or local variables.

## APIs And Generated Interfaces

The public API surface is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field low-bit position.
- `<REGISTER>__<FIELD>_MASK` gives the 32-bit bitmask for the field.

Major register groups visible in this chunk include:

- Front-end/context and scratch state: remaining `UVD_RB_ARB_CTRL` masks, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CXW_*`, `UVD_TOP_CTRL`, frame geometry placeholders (`UVD_YBASE`, `UVD_UVBASE`, `UVD_PITCH`, `UVD_WIDTH`, `UVD_HEIGHT`, `UVD_PICCOUNT`), `UVD_SCRATCH_NP`, `UVD_VERSION`, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.
- `uvd0_ecpudec`: VCPU cache and non-cache aperture offsets/sizes, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE`, and `UVD_VCPU_TRCE_RD`.
- `uvd0_uvd_mpcdec`: MPC memory-picture/cache controls and counters such as `UVD_MP_SWAP_CNTL`, luma/chroma search/hit counters, `UVD_MPC_CNTL`, pitch, mux/ALU selectors, and latency counters.
- `uvd0_uvd_rbcdec`: ring-buffer and indirect-buffer fields for `UVD_RBC_*`, semaphore command/address/timeout controls, `UVD_ENGINE_CNTL`, `UVD_JOB_START`, and `UVD_RBC_BUF_STATUS`.
- `uvd0_uvdgendec`: the visible `UVD_LCM_CGC_CNTRL` clock-gating control fields.
- `uvd0_lmi_adpdec`: 64-bit BAR low/high fields for RBC RB/IB, LBSI, VCPU cache/non-cache, and MMSCH non-cache apertures; VMID packing registers; LMI coherency, urgency, arbitration, latency, status, perfmon, RBC VMID, and memory credit fields.
- `uvd0_uvdnpdec`: media DMA command/status/control and encode/WIG pipeline busy bits under `MDM_DMA_*`, `MDM_ENC_PIPE_BUSY`, and `MDM_WIG_PIPE_BUSY`.
- `lmi_adp_indirect`: CRC readback registers `UVD_LMI_CRC0` through `UVD_LMI_CRC3`.
- VCN/JPEG 2.6.0 RAS additions appended to this VCN 2.5 header: `UVD_RAS_VCPU_VCODEC_STATUS`, `UVD_RAS_MMSCH_FATAL_ERROR`, `VCN_RAS_CNTL`, `UVD_VCPU_INT_EN__RASCNTL_VCPU_VCODEC_EN`, `UVD_SYS_INT_EN__RASCNTL_VCPU_VCODEC_EN_MASK`, and `UVD_RAS_JPEG0_STATUS`/`UVD_RAS_JPEG1_STATUS`.

Consumers normally combine these constants with AMD register access helpers such as `RREG32`, `WREG32`, `WREG32_P`, `RREG32_SOC15`, `WREG32_SOC15`, and field helper macros that derive mask/shift names from a register and field.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by driver code that includes this header and uses these constants to:

- Enable, reset, or halt VCPU/VPU blocks with `UVD_VCPU_CNTL` fields such as `CLK_EN`, `BLK_RST`, `ABORT_REQ`, `TIMEOUT_DIS`, and `PRB_TIMEOUT_VAL`.
- Program command submission through RBC ring-buffer and IB registers, including write/read pointers, polling, no-fetch/no-update modes, and VCPU access enablement.
- Configure semaphore waits/signals and timeout reporting by writing `UVD_SEMA_*` fields.
- Program LMI address windows, VMIDs, coherency, urgency, arbitration, status polling, and performance counters.
- Poll media DMA and encode/WIG busy masks before reset, shutdown, or power-gating transitions.
- Enable or rearm RAS poison/error interrupt signaling through the appended VCN/JPEG 2.6.0 RAS masks.

## State And Data Flow

This header owns no mutable software state. The state described here lives in hardware registers, and the data flow is from symbolic generated constants into MMIO register values:

- Address and aperture state is represented by offset/size masks for VCPU cache regions, VCPU non-cache regions, MMSCH non-cache regions, and paired 64-bit BAR low/high registers.
- Command processor state is represented by RBC RB/IB size, read/write pointer, pointer-polling, buffer-valid, and job-start fields.
- Synchronization state is represented by semaphore command, phase, VMID, address, enable, timeout counter, and timeout-status fields.
- Memory-interface policy/state is represented by LMI coherency enables, urgent/stall assertions, MC/UMC request credits, VMID selectors, latency counters, CRC selection/reset, and clean/idle status bits.
- VCPU and tracing state is represented by clock/reset/debug/JTAG/timeout controls, processor ID, trace PC, and trace data fields.
- Pipeline activity state is represented by `MDM_DMA_STATUS`, `MDM_ENC_PIPE_BUSY`, and `MDM_WIG_PIPE_BUSY` bitfields for DMA engines, encode stages, MIF reads/writes, BSP FIFOs, and LCM emptiness.
- RAS state is represented by poisoned virtual-function/physical-function status bits and RAS control bits for interrupt enable, PMI enable, rearm, stall, and readiness.

Many registers are full-width data, address, counter, or scratch fields with `0xFFFFFFFFL` masks. Others pack small VMID or selector fields in repeated 4-bit or 2-bit lanes.

## Dependencies

This chunk depends on the rest of `vcn_2_5_sh_mask.h` for the include guard, earlier address blocks, and the beginning of the first visible `UVD_RB_ARB_CTRL` group. It pairs with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_offset.h`, which defines the corresponding MMIO register offsets.

Known direct include consumers visible in the tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c`

The same generated macro names are also shared conceptually with other VCN/UVD generations. Searches show related masks such as `UVD_VCPU_CNTL__*`, `UVD_LMI_CTRL__*`, and `UVD_RBC_RB_CNTL__*` used across `vcn_v*` and older `uvd_v*` implementation files, so the semantics are part of a broad AMD video-driver register ABI even when this exact header is VCN 2.5-specific.

Runtime correctness depends on matching these mask/shift definitions to the exact ASIC register map, using the correct offset header, and preserving generated macro names expected by helper macros and driver code.

## Risks And Edge Cases

The chunk starts at line 2545 inside `UVD_RB_ARB_CTRL`: several shifts and earlier masks for that register are outside the requested range. A merged per-file report should avoid treating this chunk's first four masks as a complete register description.

The `#endif` at line 3660 closes the file include guard that was opened near the top of the file, outside this chunk. This chunk is the file tail, not a standalone header fragment.

The appended comments explicitly label several definitions as `VCN 2_6_0` or `JPEG 2_6_0` even though the file name is `vcn_2_5_sh_mask.h`. That is likely intentional compatibility/backport surface for RAS fields used by VCN 2.5-era code, but it is a cross-generation naming hazard for maintainers.

The masks are hardware ABI. Incorrect edits can break video firmware boot, ring-buffer submission, semaphore synchronization, address-window programming, VMID isolation, LMI coherency/urgency, power/reset sequencing, busy polling, or RAS interrupt handling.

Some fields are multi-bit selectors or counters rather than booleans, for example `UVD_MP_SWAP_CNTL` two-bit lanes, VMID packing fields, LMI credit fields, and timeout/count fields. Treating every mask as a single flag would misprogram registers.

Several registers use split 64-bit BAR low/high definitions. Callers must coordinate the low and high halves and use the matching offset macros from the offset header; this chunk does not define ordering or write sequencing requirements.

## Unresolved Cross-Chunk References

Earlier chunks contain the file header, include guard opening, previous address blocks, and the beginning of `UVD_RB_ARB_CTRL` including its shifts and first masks. The semantic context for the generic UVD top/scratch/frame-placeholder registers also begins before this chunk.

The actual `mm...` register offset macros are outside this file in `vcn_2_5_offset.h`; this chunk only gives field layout within registers.

The numeric meanings of encoded fields such as swap modes, semaphore request commands, engine start modes, VMID ownership, latency/perfmon selector values, LMI request modes, and RAS interrupt behavior are not defined here. They must be resolved from AMD hardware documentation or driver code such as `vcn_v2_5.c` and related VCN/JPEG generation files.

The visible VCN/JPEG 2.6.0 RAS additions require cross-checking with `vcn_2_6_0_sh_mask.h` and RAS handling code to determine why they are present in this VCN 2.5 header and which ASICs consume them.

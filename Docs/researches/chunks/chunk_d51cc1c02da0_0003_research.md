# Chunk Research: chunk_d51cc1c02da0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`  
Line range: 4743-7295

## Scope

This chunk is a generated AMD VCN 4.0.0 register shift/mask header slice. It contains only preprocessor constants for bitfield shifts and masks: there are no C functions, structs, variables, or executable statements.

The requested range starts inside the `UVD_LMI_SPH` bitfield group, covers the tail of LMI control/status fields, then complete JPEG decode/JRBC/JMI/JPEG-common/clock-gating/power-management/ring-buffer/MMSCH blocks. It ends inside the first low BAR definition of the next `uvd0_slmi_adpdec` address block.

## APIs and Macro Surface

The public API surface is the generated macro namespace consumed by AMDGPU VCN/JPEG/MM scheduler code. Each hardware register field is represented by a pair of compile-time constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit position used when packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to isolate or update that field.

Major macro families visible in this range:

- Lines 4743-4975: tail of LMI/SPH plus `UVD_LMI_VCPU_CACHE_VMID`, `UVD_LMI_CTRL2`, `UVD_LMI_URGENT_CTRL`, `UVD_LMI_CTRL`, `UVD_LMI_STATUS`, LMI perf counters, ADP byte-swap controls, RBC VMID fields, MC credit fields, indirect ADP index/data, prefetch controls, MIF reference BAR fields, and `VCN_RAS_CNTL`.
- Lines 4976-5238, `uvd0_jpegnpdec`: JPEG engine control, JPEG ring-buffer base/write/read/size, decode counters, SPS metadata, timers, scratch, interrupt enable/status bits, tier controls/status, output-buffer pointers, pitch fields, GFX8/GFX10 tiling/address configuration, output XY, generic command/data/index/data registers, and JPEG soft reset.
- Lines 5239-5356, `uvd0_uvd_jrbc_dec`: JPEG ring-buffer controller fields for write/read pointers, ring control, IB size, urgent control, reference data, conditional-read timers, soft reset, status/error/interrupt bits, RB/IB buffer status, preempt command/fence data, ring size, and scratch.
- Lines 5357-5928, `uvd0_uvd_jmi_dec`: JPEG memory-interface controls for urgent behavior, JPEG and encoded-JPEG page-fault control, JMI/LMI/JRBC/JPEG/EJRBC/scaler controls, drop and memcheck clamping fields, VMIDs, safe address fields, latency/perfmon counters, clean status, numerous 64-bit BAR low/high pairs for JPEG/JRBC/EJPEG/scaler/atomic/fence paths, swap controls, JMI control/atomic fields, RAS controls, and JPEG2 page-fault control.
- Lines 5929-6155, `uvd0_uvd_jpeg_common_dec`: JPEG common soft-reset status, system interrupt enable/status/ack, memcheck interrupt enable/status/ack, master interrupt enable, IH control, and JRBBM arbitration control.
- Lines 6156-6276, `uvd0_uvd_jpeg_common_sclk_dec`: JPEG clock-gating gate/control/status fields, common/decoder/JPEG2/encoder memory clock-gating controls, soft reset 2, and JPEG perf-bank configuration/event/count fields.
- Lines 6277-6929, `uvd0_uvd_pg_dec`: power-gating FSM config/status, power status, JPEG power status, indirect PG access, harvesting status, dynamic power-gating LMA controls/data/mask/pause, scratch registers, firmware version, page-fault status/clear masks, address config fields, general-purpose counter controls, VCLK/DCLK DS controls, timestamp counters, `VCN_FEATURES`, GPU IOV/RAS status, PMI arbitration RAS control, scratch 15-32, version fields, doorbell controls, aggregate doorbell controls/masks, ring enable and write-pointer control, multiple ring read/write pointer fields, and `UVD_DPG_LMA_CTL2`.
- Lines 6930-7280, `uvd0_mmsch_dec`: MMSCH microcode/SRAM address/data fields, VF/DB/context SRAM offsets, interrupt/status/ack fields, VF VMID/context/GPCOM/mailbox fields, scheduler control, noncache windows, process state, last memory access tracking, scratch registers, GPUIOV scheduler/cmd/status/vm-busy/active-function/data-word groups for instances 0-2, context descriptors, VFID FIFO head/tail fields, NACK status, mailbox data, and VM busy status.
- Lines 7281-7295, start of `uvd0_slmi_adpdec`: first two complete MMSCH noncache BAR pairs for NC0/NC1 and the start of `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated hardware-register ordering grouped by address-block comments.

That ordering still matters to downstream code:

- Driver code includes this header with the matching `vcn_4_0_0_offset.h` register offsets, then combines offset macros with these shift/mask macros in MMIO read/modify/write paths.
- Control sequences such as VCN/JPEG boot, suspend, resume, ring setup, reset, page-fault handling, interrupt setup, and power-gating are implemented outside this header. This chunk provides the bit positions those flows use.
- Repeated instance groups encode control-flow choices made elsewhere. For example, driver code chooses between base VCN rings, JPEG/EJPEG rings, UMSCH rings, audio rings, MMSCH GPUIOV instance 0-2, or JPEG/JPEG2 memory paths by selecting the corresponding macro family.

Repository search confirms several visible fields are used by nearby AMDGPU code, including `UVD_LMI_CTRL2__RE_OFLD_MIF_WR_REQ_NUM__SHIFT`, `UVD_LMI_CTRL2__STALL_ARB_UMC_MASK`, `VCN_RB_ENABLE__RB1_EN_MASK`, `VCN_RB_ENABLE__AUDIO_RB_EN_MASK`, and `UVD_JRBC_RB_CNTL__RB_NO_FETCH_MASK`.

## State and Data Semantics

The macros describe hardware-visible MMIO state, not C-owned state. Important state categories in this chunk include:

- LMI and memory-interface state: coherency enables, urgent/stall controls, CRC controls, MC/UMC clean/idle status, MC credits, byte-swap policy, VMIDs, BAR low/high address halves, page-fault controls, safe-address/memcheck fields, latency counters, perf counters, and clean-status bits.
- JPEG decode/JPEG2/encoded-JPEG state: request enables, ring-buffer pointers and sizes, output-buffer pointers, pitch and tiling/address modes, decode/tier counters, SPS metadata, generic command/data ports, interrupts, reset, preemption, fence data, page-fault status, and power/clock-gating fields.
- JRBC and generic ring-buffer state: no-fetch and read-pointer-write enables, pre-write timers, RB/IB sizes, conditional read timers, buffer-valid/read/write address status, job-done/error/trap/preempt status, and interrupt enable/ack bits.
- Power-management state: PG FSM per-subblock config/status, UVD/JPEG power mode/status, dynamic power-gating pause request/ack bits, LMA access controls, VCLK/DCLK deep-sleep controls, clock gate status, memory light/deep/shutdown controls, and harvesting disable flags.
- Error and reliability state: VCN/JMI/RAS control/status bits, page-fault occurred/clear fields, GPU IOV status, MMSCH fatal-error flags, JPEG RAS status, memcheck interrupt sources, and NACK status.
- Scheduler and virtualization state: MMSCH microcode and SRAM access windows, VF VMID/context/GPCOM/mailbox fields, scheduler control fields, noncache windows, GPUIOV command execution/status/vm-busy/active-function fields, per-instance scheduler blocks, and VFID FIFO pointers.
- Doorbell and ring state: `VCN_*_DB_CTRL` and `VCN_AGDB_*` expose offset/enabled/hit fields; `VCN_RB_ENABLE` and `VCN_RB_WPTR_CTRL` enable ring engines and write-pointer client-side behavior; read/write pointer macros expose RB, output, audio, and RBC pointer fields.

Most `*_64BIT_BAR_LOW` and `*_64BIT_BAR_HIGH` groups are full-width 32-bit halves of 64-bit hardware addresses. VMID fields are usually 4-bit masks. Ring pointers and sizes in this slice commonly shift by 4 and mask high enough to imply alignment requirements enforced by hardware and driver code.

## Dependencies

This header slice depends on the generated AMD VCN register model and is not useful by itself. Key dependencies are:

- The matching VCN 4.0.0 offset header that defines `mm...` register addresses for the same register names.
- AMDGPU SOC15/MMIO helper macros that perform register read/write/update operations using offsets and field masks.
- Runtime VCN/JPEG/MMSCH code in `drivers/gpu/drm/amd/amdgpu`, including VCN 4.x setup paths, JPEG ring setup, and `umsch_mm_v4_0.c`.
- Adjacent chunks of this same header for field groups split at the requested line boundaries.
- Hardware/firmware contracts for MMSCH microcode, GPUIOV mailbox command formats, ring-buffer semantics, VMID meaning, page-fault handling, power-gating handshakes, and RAS interrupt behavior.

## Risks and Edge Cases

- The file is generated hardware ABI. A wrong shift or mask can compile cleanly but corrupt MMIO programming at runtime.
- The range begins mid-register: line 4743 is `UVD_LMI_SPH__STS_OVERFLOW__SHIFT`, while earlier `UVD_LMI_SPH` shifts are in the preceding chunk.
- The range ends mid-register: line 7295 defines only `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW__BITS_31_0__SHIFT`; its mask and the high half are outside this chunk.
- Some generated names contain spelling artifacts such as `FUNCTINO_ID`/`NEXT_FUNCTINO_ID` in MMSCH GPUIOV command-control fields. Consumers must use the generated spelling exactly.
- Many fields are write-one/ack/clear/status style by naming convention (`*_ACK`, `*_CLEAR`, `*_OCCURED`, `*_HIT`, `*_READY`, `*_BUSY`). The header does not encode access type, so callers need the hardware programming sequence.
- Repeated ring, doorbell, JPEG/JPEG2, JRBC/EJRBC, and MMSCH GPUIOV groups are easy to confuse because they differ mainly by prefix or instance suffix.
- Several control fields imply ordering constraints outside the header: reset/status polling, power-gating request/ack, page-fault clear after status capture, ring no-fetch before pointer writes, and interrupt ack after status read.
- BAR high/low pairs are exposed as independent 32-bit fields. Runtime code must handle address splitting, ordering, and any required alignment consistently.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `UVD_LMI_SPH` and earlier LMI/cache/VMID groups that lead into this range.
- The following chunk is needed to complete `UVD_LMI_MMSCH_NC2_64BIT_BAR_LOW`, the rest of the `uvd0_slmi_adpdec` noncache BAR/VMID fields, and any later VCN 4.0.0 shift/mask definitions.
- Matching offset definitions are required to map every `UVD_*`, `VCN_*`, `JPEG_*`, `JRBBM_*`, and `MMSCH_*` shift/mask macro to an MMIO address.
- Runtime users outside this header should be cross-referenced in a merged report to explain actual programming flows for VCN boot/reset, JPEG ring operation, UMSCH/MMSCH scheduling, power management, page-fault handling, interrupts, and RAS.
- Hardware access semantics such as read-only/write-one-to-clear/reserved bits are not fully visible in this generated mask slice and require register documentation or driver usage review.

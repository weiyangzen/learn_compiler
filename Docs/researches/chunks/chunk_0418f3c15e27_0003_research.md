# Chunk Research: chunk_0418f3c15e27_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 4764-7374

## Scope And Purpose

This chunk is a large middle/tail slice of the generated AMD VCN 5.0.0 shift/mask header. It contains C preprocessor constants for hardware register bitfields only. There are no functions, structs, enums, executable statements, local variables, or direct runtime side effects in this range.

The visible API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Callers pair these definitions with companion register-address constants from `vcn_5_0_0_offset.h` and AMDGPU register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

Within lines 4764-7374 there are 2129 `#define` lines: 1074 shift definitions and 1055 mask definitions. The range starts immediately after the first `UVD_JPEG_DEC_PF_CTRL` shift line, so that register is boundary-split. The range ends partway through `UVD_MEMCHECK_VCPU_INT_STAT`; its remaining masks and following ACK definitions are outside this chunk.

## Register Family Map

- Lines 4764-4911 continue `addressBlock: uvd_uvd_jmi0_uvd_jmi_dec`. These macros describe JPEG decode prefetch, JRBC/JPEG LMI arbitration controls, JPEG/JRBC drop controls, VMID fields, 64-bit BAR low/high halves for JPEG preempt fences, JRBC ring buffers, JRBC memory writes, JPEG read/write apertures, JRBC IB apertures, JMI swap controls, and JMI atomic write controls.
- Lines 4913-5014 cover `addressBlock: uvd_uvd_jmi_common_dec`. This block exposes JADP/JMI urgent control, JMI arbiter stall/urgent controls, JPEG memcheck safe-address/clamping registers, JMI latency/performance counters, clean status, and `UVD_JMI_CNTL` power-gating status.
- Lines 5016-5215 cover `addressBlock: uvd_uvd_jpeg_common_dec`. These registers define JPEG soft-reset status, system interrupt enable/status/ack pairs, JPEG memcheck interrupt enable/status/ack pairs, JPEG master interrupt enable, IH routing controls, and JRBBM arbiter controls.
- Lines 5217-5314 cover `addressBlock: uvd_uvd_jpeg_common_sclk_dec`. This is the JPEG clock-gating and performance-bank section: `JPEG_CGC_GATE`, `JPEG_CGC_CTRL`, `JPEG_CGC_STATUS`, common/decoder/encoder memory clock-gating controls, and JPEG performance bank configuration, event selection, and counters.
- Lines 5316-5946 cover `addressBlock: uvd_uvd_pg_dec`. This is the broad VCN power-management and top-level control section: IPX DLDO configuration/status, VCN/JPEG power status, MC DJPEG space fields, DPG indirect index/data/mask/pause, scratch registers, DPG VCPU cache apertures, register filter/security violation reporting, firmware/PF status, VCPU error detection/reporting registers, MMSCH/atomic address-space controls, GFX address config, GP counters, VCLK/DCLK deep-sleep controls, feature capability bits, GPUIOV and RAS status, version fields, doorbell controls, AGDB controls/masks, ring-buffer enable/write-pointer controls, and ring pointer registers.
- Lines 5948-5969 cover `addressBlock: uvd_mmsch_dec`. This small virtual-function MMSCH area defines VMID, context address/size, and host/response mailbox fields.
- Lines 5971-6213 cover `addressBlock: uvd_vcn_umsch_dec`. These macros describe UMSCH MES and scheduler control, AGDB write pointers, four mailbox/response pairs, spare registers, UTCL1 control, MES busy flags, UMSCH ring base/size/rptr/wptr, master interrupt and IH routing, UMSCH system interrupt enable/status/ack/source, IH context control, UMSCH force controls, and MES reset control.
- Lines 6215-6753 cover `addressBlock: uvd_vcn_cprs64dec`. This is the MES processor register block: program counter and trap/vector starts, machine control, pipe priority counters, per-pipe priorities, interrupt enables and data registers, scratch/index/data registers, RISC-style machine CSRs (`MSTATUS`, `MEPC`, `MCAUSE`, `MBADADDR`, `MIP`, `MISA`, vendor/arch/implementation/hart IDs), instruction/data cache operation controls, cycle/time/retired-instruction counters, general-purpose register pairs, local aperture/base/mask registers, performance count control, pending interrupt, and 16 data-cache aperture base/mask/control triplets.
- Lines 6755-6799 cover `addressBlock: uvd_vcn_hypdec`. These fields provide MES instruction/data base low/high registers, mirrored `MIBASE`/`MDBASE` values, instruction/data base control, and instruction/data bounds.
- Lines 6801-6915 cover `addressBlock: uvd_slmi_adpdec`. This block defines eight MMSCH non-cacheable 64-bit BAR pairs, packed VMID fields for NC0-NC7, LMI MMSCH control fields, MMSCH LMI status, UMSCH IOV active function ID, and UMSCH LMI status.
- Lines 6917-7090 cover `addressBlock: uvdctxind`. These are context-indirect clock-gating and scratch/control registers: `UVD_CGC_MEM_CTRL`, `UVD_CGC_CTRL2`, memory deep-sleep and shutdown controls, software scratch registers 00-15, IH semaphore control, and miscellaneous feature control.
- Lines 7092-7374 start `addressBlock: lmi_adp_indirect`. The visible portion contains LMI CRC registers, `UVD_LMI_SWAP_CNTL2`, `UVD_MEMCHECK_SYS_INT_EN`, `UVD_MEMCHECK_SYS_INT_STAT`, `UVD_MEMCHECK_SYS_INT_ACK`, `UVD_MEMCHECK_VCPU_INT_EN`, and the first part of `UVD_MEMCHECK_VCPU_INT_STAT`.

## APIs And Exported Surface

The chunk exports register-field constants used by VCN 5.0.x driver code. Local include users include `jpeg_v5_0_0.c`, `jpeg_v5_0_1.c`, `jpeg_v5_0_2.c`, `vcn_v5_0_0.c`, `vcn_v5_0_1.c`, and `vcn_v5_0_2.c`, all of which include both `vcn_5_0_0_offset.h` and this shift/mask header.

Important exported macro groups include:

- LMI/JMI/JRBC/JPEG register fields for ring-buffer and indirect-buffer address programming, VMID selection, byte swapping, arbitration waits, burst sizing, preempt fences, and atomic writes.
- JPEG interrupt fields for normal system interrupts, memcheck interrupts, master interrupt enablement, and interrupt-handler routing/status.
- Clock/power fields for JPEG clock gating, VCN/JPEG power status, DPG pause/cache configuration, VCLK/DCLK deep sleep, register filtering, security violation reporting, and feature bits.
- Doorbell and ring-buffer fields for JPEG and VCN rings, including RB1-RB4, UMSCH RB, common RB DB controls, AGDB controls/masks, RB enable fields, write-pointer controls, and read/write pointer registers.
- UMSCH/MES fields for scheduler mailboxes, system interrupts, ring state, reset/force controls, MES instruction/data bases, CSRs, counters, interrupt data, GP registers, and cache apertures.
- LMI adapter and memcheck fields for MMSCH non-cacheable windows, VMIDs, status, swap control, CRC readouts, and error enable/status/ack bitmaps.

The macros are stable compile-time names, not callable APIs. Their practical contract is exact bit layout: downstream code may compile correctly while behaving incorrectly if a shift/mask is wrong.

## Control Flow

There is no runtime control flow. The only execution-time behavior comes from driver code outside this header that reads, writes, or read-modify-writes registers using these constants.

The declarative ordering follows generated register order grouped by address block. Repeated patterns are prominent:

- Many low/high 64-bit BAR registers expose one full-width `BITS_31_0` or `BITS_63_32` field.
- Interrupt families use enable, status, and ack registers with closely related field names and bit positions.
- Scratch, mailbox, ring pointer, CRC, counter, and data registers often expose a single 32-bit payload field.
- MES aperture registers repeat base/mask/control triplets for apertures 0-15.

## State And Data Effects

This chunk defines no software state and performs no I/O by itself. It models hardware state layout for:

- JPEG/JRBC memory-facing state: BARs, VMIDs, memory swap modes, arbitration, burst sizes, drops, preemption fence targets, and atomic write properties.
- Interrupt state: enable bits, status bits, ack bits, IH client/source select fields, soft-reset completion bits, and master interrupt enable bits.
- Clock and power state: clock-gate enables/status, memory clock-gating/deep-sleep/shutdown controls, power status flags, DPG pause/cache controls, and deep-sleep clock controls.
- Firmware/virtualization/security state: firmware version fields, PF status, GPUIOV status, register filter enables, security violation reporting, VCPU error detection and error instruction addresses.
- Queueing and scheduler state: doorbell offsets/enables, ring pointer registers, UMSCH mailbox/response registers, UMSCH/MES busy/reset/force fields, and MES pipe priority state.
- Memory protection/diagnostic state: safe-address/clamping controls, memcheck enable/status/ack bitmaps, LMI CRC registers, MMSCH LMI status, and UMSCH LMI status.

Full-width masks such as `0xFFFFFFFFL` appear frequently and should be treated as intentional 32-bit payload fields rather than absent subfielding.

## Dependencies And Integration Points

- Direct syntactic dependency is only the C preprocessor and the header guard opened earlier in the file.
- Semantic correctness depends on the AMD VCN 5.0.0 hardware register database that generated this file.
- Actual MMIO/indirect-register addresses are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h`; this `_sh_mask.h` chunk only gives field positions.
- AMDGPU call sites combine these masks/shifts with register access macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and VCN/UMSCH-specific wrappers.
- The UMSCH/MES field names are also relevant to `umsch_mm_v4_0.c`, which programs `VCN_MES_CNTL` fields such as `MES_INVALIDATE_ICACHE`, pipe reset/active flags, and halt/step controls.
- Generated naming conventions matter. Parsers must preserve doubled suffixes where a hardware field name itself contains words like `MASK`, `STATUS`, or `CTRL`.

## Risks And Failure Modes

- Boundary truncation: line 4764 begins after `UVD_JPEG_DEC_PF_CTRL__DEC_PF_HANDLING_DIS__SHIFT`, so a complete register-level report needs the prior chunk. Line 7374 ends before the full `UVD_MEMCHECK_VCPU_INT_STAT` mask set and later VCPU ACK definitions.
- Generated-header drift is high risk. A one-bit error in a mask or shift can silently target the wrong hardware behavior while all C code still compiles.
- Repeated register families are easy to mis-index. `NC0`-`NC7`, `RB1`-`RB4`, AGDB 0-5, mailbox 0-3, aperture 0-15, and scratch 00-15 names are structurally similar but distinct.
- Enable/status/ack interrupt families are deliberately similar but not interchangeable. Writing an ACK mask where an enable mask is expected, or reading a status macro from the wrong family, can break interrupt handling.
- Access semantics are not encoded. The macros do not indicate read-only, write-one-to-clear, sticky, destructive-on-read, indirect-indexed, reset-sensitive, firmware-owned, or sequencing-sensitive fields.
- UMSCH/MES and DPG controls are sequencing-sensitive in likely consumers. Reset, halt, cache invalidate, mailbox, ring base, and interrupt setup must be coordinated with firmware and scheduler state outside this header.
- Address-space and VMID fields affect GPU memory access isolation. Misprogramming BAR low/high halves, VMIDs, swap controls, or memcheck safe addresses can produce hangs, data corruption, or isolation failures.
- Several fields expose reserved/spare or status-like hardware bits. Driver code should avoid treating such fields as normal policy knobs without matching hardware documentation.

## Unresolved Cross-Chunk References

- The beginning of `UVD_JPEG_DEC_PF_CTRL` is immediately before this range, including `DEC_PF_HANDLING_DIS__SHIFT` at line 4763.
- The remainder of `UVD_MEMCHECK_VCPU_INT_STAT` and subsequent `UVD_MEMCHECK_VCPU_INT_ACK` definitions are after line 7374.
- The file header, include guard opening, earlier VCN/JPEG/JRBC register families, and final include guard close are outside this chunk.
- Companion register offset definitions in `vcn_5_0_0_offset.h` are required to map these field definitions to real MMIO or indirect register addresses.
- Higher-level driver sequencing for JPEG setup, VCN power management, UMSCH/MES programming, interrupts, memcheck handling, virtualization, and RAS recovery is outside this generated header.

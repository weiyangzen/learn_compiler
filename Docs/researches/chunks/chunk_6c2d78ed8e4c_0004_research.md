# Chunk Research: chunk_6c2d78ed8e4c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`  
Line range: 7123-9718

## Scope

This chunk is a generated AMD VCN 4.0.3 register shift/mask header section. It contains C preprocessor `#define` constants for hardware register bit positions and masks, plus generated register/address-block comments. It has no functions, structs, enums, executable statements, or software-owned storage.

The slice starts inside the tail of `UVD_PGFSM_STATUS`, covers VCN/UVD power, DPG, scratch/status, page-fault, RAS, doorbell, ring-buffer, MMSCH, S/LMI, JRBC instance, and JMI instance bitfield definitions, and ends immediately after the first register of the `aid_uvd0_uvd_jmi5_uvd_jmi_dec` address block.

## APIs And Data Surface

The exported API surface is macro-only. Consumers combine these macros with companion register-address macros from nearby generated ASIC headers to build register values, extract fields from MMIO reads, and perform register read-modify-write operations.

Major visible macro groups:

- Power and gating state: trailing `UVD_PGFSM_STATUS` fields, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_PG_IND_INDEX/DATA`, `UVD_DPG_LMA_*`, `UVD_DPG_PAUSE`, VCPU cache BAR/offset/VMID fields, `UVD_DPG_CLK_EN_VCPU_REPORT`, and clock deep-sleep controls for `UVD_VCLK_DS_CNTL` and `UVD_DCLK_DS_CNTL`.
- Memory space and cache windows: JPEG decoder/encoder read/write space masks, MMSCH non-cache spaces, UVD atomic space, S/LMI MMSCH NC0-NC7 64-bit BAR low/high definitions, MMSCH LMI control/status, and LMI/JMI address BAR fields.
- Security, filtering, firmware, error, and RAS state: `CC_UVD_HARVESTING`, `UVD_REG_FILTER_EN`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_FW_VERSION`, `UVD_PF_STATUS`, VCPU error-detect ranges and error address fields, `UVD_GPUIOV_STATUS`, VCPU/VCODEC and JPEG RAS status, MMSCH fatal/RAS controls, and PMI arbitration RAS controls.
- Scratch, counters, version, and feature capability: `UVD_SCRATCH1` through `UVD_SCRATCH15`, `UVD_SCRATCH32`, `UVD_FREE_COUNTER_REG`, `UVD_TSC_LOWER/UPPER`, `VCN_FEATURES`, `UVD_VERSION`, and `UVD_GFX8/GFX10_ADDR_CONFIG`.
- Ring and doorbell controls: `VCN_JPEG_DB_CTRL1` through `VCN_JPEG_DB_CTRL7`, `VCN_JPEG_DB_CTRL`, `VCN_RB_DB_CTRL`, `VCN_RB1_DB_CTRL` through `VCN_RB4_DB_CTRL`, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, and read/write pointer fields for UVD, output, audio, and RBC rings.
- MMSCH scheduler and virtualization: ucode/SRAM address-data registers, VF SRAM/DB/context offsets, control and interrupt registers, VF VMID/context/GPCOM/mailbox fields, non-cache windows, processor state, last memory access reporting, scratch fields, GPU IOV scheduling blocks 0-2, command control/status, active function IDs, VM busy status, VFID FIFOs, NACK status, mailbox data, and IP-specific scheduling/status variants.
- JRBC decode command rings: repeated `UVD_JRBC1` through `UVD_JRBC7` blocks define ring write/read pointers, ring control, indirect buffer size, urgent control, conditional read timers, soft reset, status bits, ring/IB buffer status, preempt commands and fence data, ring size, and scratch fields.
- JMI decode memory interfaces: repeated `UVD_JMI1` through `UVD_JMI4` blocks define JPEG decoder page-fault control, JRBC/JPEG LMI controls, drop bits, JRBC IB/RB/JPEG/preempt VMIDs, 64-bit BAR low/high pairs for preempt fences, ring buffers, memory writes, JPEG read/write, indirect buffers, byte-swap controls, and atomic write controls. The chunk also includes the opening `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL` register.

## Control Flow

There is no runtime control flow in this header slice. The order is register-layout order, with each register comment followed by paired `__SHIFT` and `_MASK` macros for its fields.

The implied downstream access pattern is conventional generated-register usage:

- To write a field, driver code clears the field mask, shifts the new value by the `__SHIFT`, applies the `_MASK`, and writes the result through MMIO helpers.
- To read a field, driver code masks the register value and shifts it back by the matching `__SHIFT`.
- For low/high BAR pairs, downstream code must split or combine 64-bit GPU addresses using the low `BITS_31_0` and high `BITS_63_32` register fields.
- For repeated hardware instances, control flow is external to this file. The header encodes instances by macro prefix, such as `UVD_JRBC1` through `UVD_JRBC7` and `UVD_JMI1` through `UVD_JMI5`, rather than providing loops or tables.
- Indexed access is implied by pairs such as `UVD_PG_IND_INDEX/DATA`, MMSCH ucode/SRAM address-data registers, and DPG LMA control/data/mask registers, but sequencing and polling rules are not included here.

## State

This chunk does not create software state. It describes VCN/UVD hardware register state.

Visible state categories include:

- Power-management state for UVD and JPEG blocks, including power status, power-gating mode, clock-gating mode, snoop-disable bits, DPG pause request/ack bits, and stall controls.
- Memory-interface state for JPEG, MMSCH, JRBC, JMI, VCPU cache, atomics, VMID selection, BAR base addresses, read/write burst behavior, endian/byte-swap configuration, and drop/clamping/urgency behavior.
- Firmware and diagnostics state, including firmware version, free counters, timestamp counters, scratch registers, VCPU error windows, instruction error addresses, page-fault occurrence/clear bits, and security register violation reports.
- RAS and virtualization state for GPUIOV, VF contexts, command scheduling, active functions, VM busy bits, VFID FIFO state, MMSCH mailbox traffic, and fatal/error status reporting.
- Ring-buffer state for the main UVD rings, output/audio/RBC rings, JPEG doorbells, per-ring enablement, write-pointer controls, JRBC ring pointers, indirect buffers, preemption commands, preempt fence data, and buffer status flags.
- Feature and version state exposed through `VCN_FEATURES` and `UVD_VERSION`, including codec-feature capability bits and hardware revision metadata fields.

## Dependencies

This chunk depends on the rest of `vcn_4_0_3_sh_mask.h` for complete bitfield coverage. The first visible lines are not the start of `UVD_PGFSM_STATUS`, and the last visible block is only the beginning of the `UVD_JMI5` register group.

Consumers also need the companion generated register-offset header for VCN 4.0.3 to locate the MMIO registers represented by these masks. The macros here only describe field positions and masks; they do not expose register addresses, reset values, legal enumerations, access permissions, or read/write side effects.

Likely users are AMDGPU VCN, JPEG, MMSCH, power-management, virtualization, and reset/error paths under `drivers/gpu/drm/amd/`. Those users typically include generated `asic_reg` headers and higher-level register helper macros that bind register addresses to these mask/shift definitions.

Hardware-level dependencies visible in the names include VCN/UVD DPG and clock/power-gating rules, GPU virtual memory VMID assignment, MMSCH scheduler protocol, GPU IOV VF scheduling/mailbox protocol, JRBC ring and indirect-buffer programming, JPEG decode preemption, RAS/page-fault handling, and JMI/LMI memory transaction behavior.

## Risks

- Mask/shift accuracy is critical. A one-bit error can alter adjacent hardware fields, especially in dense status/control registers such as `UVD_PF_STATUS`, `VCN_FEATURES`, `MMSCH_CNTL`, `MMSCH_GPUIOV_CMD_CONTROL_*`, `UVD_JRBC*_UVD_JRBC_STATUS`, and JMI swap/atomic controls.
- Some fields are status, some are controls, and some appear to be clear bits. This header does not encode access semantics such as write-one-to-clear, read-only, sticky, or self-clearing behavior, so downstream code must follow the hardware spec and existing driver sequences.
- The repeated JRBC and JMI instance blocks are mechanically similar but instance-specific. Copying a mask from the wrong prefix, or updating one instance without the matching peers, can misprogram only a subset of JPEG decode rings or memory interfaces.
- Low/high 64-bit BAR definitions can be misordered or updated non-atomically by consumers. Incorrect address splitting affects firmware cache windows, MMSCH non-cache apertures, preempt fences, JRBC ring buffers, JPEG read/write buffers, and IB memory write targets.
- VMID and VF/GPU IOV fields are security-sensitive. Incorrect masks or shifts may route memory transactions, command scheduling, or mailbox state to the wrong virtual function or address space.
- Several generated field names include spelling as emitted by hardware headers, such as `OCCURED`. Consumers and research tooling should preserve those spellings instead of normalizing them.

## Unresolved Cross-Chunk References

- Lines before 7123 contain the beginning of `UVD_PGFSM_STATUS`, including the earlier shift definitions for the power-status fields whose masks are visible in this chunk.
- Lines after 9718 contain the remainder of `aid_uvd0_uvd_jmi5_uvd_jmi_dec`, likely mirroring the full JMI decode register pattern shown for `UVD_JMI1` through `UVD_JMI4`.
- Companion VCN 4.0.3 register address headers are outside this chunk, so exact MMIO offsets and instance base addresses cannot be resolved here.
- Driver call sites are outside this header, so this chunk alone cannot determine which masks are actively used, which fields are generated but unused, or which programming sequences require polling, ordering, locks, reset waits, or firmware coordination.
- Enumerated values and reset defaults are not present. The masks reveal bit widths, but not legal values for power states, swap modes, ring status encodings, error codes, VMID ownership, RAS policy fields, or feature capability interpretation.

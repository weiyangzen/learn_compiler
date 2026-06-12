# Chunk Research: chunk_e81815aa5f72_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_sh_mask.h`
Line range: 1-2544

## Scope

This chunk is the opening slice of the generated VCN 2.5 shift/mask header. It starts with the AMD MIT-style license, opens the `_vcn_2_5_SH_MASK_HEADER` include guard, and defines C preprocessor constants for bitfield shifts and masks used by VCN/JPEG/MMSCH register programming.

The content is data-only preprocessor API. It contains no functions, structs, enums, inline helpers, executable statements, or runtime branches. The visible address blocks are:

- `uvd0_mmsch_dec`
- `uvd0_jpegnpdec`
- `uvd0_uvd_jpeg_enc_dec`
- `uvd0_uvd_jpeg_enc_sclk_dec`
- `uvd0_uvd_jrbc_dec`
- `uvd0_uvd_jrbc_enc_dec`
- `uvd0_uvd_jmi_dec`
- `uvd0_uvd_jpeg_common_dec`
- `uvd0_uvd_jpeg_common_sclk_dec`
- `uvd0_uvd_pg_dec`
- the beginning of `uvd0_uvddec`

The requested range ends inside the `UVD_RB_ARB_CTRL` register definition. Lines 2531-2539 contain all visible `UVD_RB_ARB_CTRL__*__SHIFT` definitions, but line 2544 stops after `UVD_RB_ARB_CTRL__RBC_DROP_MASK`; the remaining masks for the same register begin at line 2545, outside this chunk.

## APIs And Data Defined

- The public API surface is `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The one non-field define is the include guard macro `_vcn_2_5_SH_MASK_HEADER`.
- Within lines 1-2544, there are 2,135 `#define` lines: 1 include-guard define, 1,069 shift defines, and 1,065 mask defines. The four-shift/mask imbalance is caused by the chunk boundary splitting `UVD_RB_ARB_CTRL`.
- Field values are literal bit positions and bit masks, typically with `L` suffixes on masks, for example `MMSCH_UCODE_ADDR__UCODE_ADDR__SHIFT 0x2`, `MMSCH_UCODE_ADDR__UCODE_ADDR_MASK 0x00003FFCL`, `UVD_RB_BASE_LO__RB_BASE_LO__SHIFT 0x6`, and `UVD_RB_BASE_LO__RB_BASE_LO_MASK 0xFFFFFFC0L`.
- The macros are paired with register offset constants from `vcn_2_5_offset.h`, not with addresses inside this file.

Major visible register families include:

- MMSCH scheduler and SR-IOV mailbox/control fields: ucode/SRAM windows, VF context and GPCOM addresses, VF mailboxes, interrupt status/acknowledge, scratch registers, GPUIOV command/status blocks, VFID FIFO head/tail fields, VM busy status fields, and NACK status.
- JPEG decode fields: JPEG request/interrupt control, decode ring base/read/write pointers, ring size, decode scratch, pitch/UV pitch, GFX8/GFX10 tiling and address config, GPCOM command/data, address mode, and decode soft reset.
- JPEG encode fields: encode interrupt enable/status, engine control, status, pitch and luma/chroma base fields, GFX10 tiling/address config, GPCOM command/data, CGC control, scratch, and soft reset.
- JRBC decode and encode ring controller fields: ring write/read pointers, ring control, IB size/update/status, urgent controls, reference data, conditional-read timer/count/enable fields, soft reset, status, preempt commands, fence data, ring size, and scratch.
- JMI/LMI fields for JPEG and JRBC memory interfaces: control bits, VMID fields, 64-bit BAR low/high fields for read/write/preempt/ring/IB paths, swap controls, perf monitor controls/counts, and `UVD_JMI_CNTL`.
- JPEG common interrupt, clock, reset, and performance fields: soft reset status, system interrupt enable/status/ack, master interrupt enable, IH control, JRBBM arbitration, CGC gate/control/status, memory clock gating controls, soft reset 2, and perf bank configuration/event/counts.
- UVD power-gating and DPG fields: PG FSM config/status, power status, PG indirect index/data, harvesting, JPEG power status, DPG LMA control/data/mask, DPG pause, scratch registers, free counter, VCPU cache BAR/offset/VMID fields, PF status, address config, and generic counters.
- Early UVD decode-core fields: status, encoder pipe busy status, soft resets, MMSCH soft reset, UVD and SUVD clock gate/status/control fields, GPCOM VCPU/SYS command and data fields, VCPU interrupt enable/ack/route fields, encoder VCPU interrupts, master/system interrupts, job done/context/no-op fields, ring buffer base/size/read/write pointer fields for multiple rings, output ring fields, and the beginning of ring-buffer arbitration control.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly when C code uses them in register programming helpers.

The typical consuming flow is:

1. `vcn_v2_5.c` or `jpeg_v2_5.c` includes both `vcn/vcn_2_5_offset.h` and `vcn/vcn_2_5_sh_mask.h`.
2. Register access macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, `SOC15_WAIT_ON_RREG`, and `SOC15_REG_OFFSET` use the offset header to select a register address.
3. Field helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, or direct bitwise operations, use this shift/mask header to build, clear, test, and extract field values.
4. The resulting register values drive hardware state changes such as power gating, ring setup, interrupt routing, firmware communication, JPEG decode/encode setup, and VCN clock gating.

Because the definitions are preprocessor constants, mistakes compile cleanly in many cases but redirect or corrupt later register programming at runtime.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware register field layout. Consumers use them to mutate MMIO register state in VCN, JPEG, MMSCH, JRBC, JMI/LMI, DPG, interrupt, and clock-gating blocks.
- Visible fields cover state for firmware and scheduler mailboxes, SRAM/ucode windows, SR-IOV VF state, VMID assignment, decode/encode ring buffers, indirect buffers, preemption fences, memory BARs, tiling/address modes, interrupt enable/status/ack bits, power/clock gate bits, soft reset bits, performance counters, and idle/busy status bits.
- Shift/mask pairs are semantic units. A shift without the matching mask, or a mask with the wrong field width, changes how `REG_SET_FIELD`, `REG_GET_FIELD`, and manual bitwise code operate.
- Some masks use full 32-bit values such as `0xFFFFFFFFL`; these represent whole-register payload fields and should not be treated as suspicious merely because they are not narrow bitfields.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.c` includes this header and uses visible fields for VCN 2.5 power, reset, ring, interrupt, MMSCH, and DPG programming.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c` includes this header and uses visible JPEG/JRBC/JMI fields for JPEG ring setup, clock gating, interrupt handling, harvesting checks, power status, tiling/address programming, and job completion polling.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_5_offset.h` is the required companion offset header. It supplies `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` constants for the same register names.
- SOC15 register access and field helpers are external dependencies, including `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, `SOC15_WAIT_ON_RREG`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- MMSCH command-buffer construction in `vcn_v2_5.c` also depends on `mmsch_v1_0.h` constants and helpers while using offsets and masks from this VCN register set.
- Interrupt source IDs come from `ivsrcid/vcn/irqsrcs_vcn_2_0.h`; the mask header defines register fields that enable, acknowledge, or route the corresponding hardware interrupt state.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A single wrong shift or mask can silently write the wrong bits in hardware registers.
- Field names are part of a token-pasting API. Renaming a register, field, `__SHIFT`, or `_MASK` suffix can break compile-time macro expansion even if the numeric value is unchanged.
- Shift and mask definitions must remain consistent with each other. For a narrow field, `(mask >> shift)` should match the field width expected by hardware and by `REG_SET_FIELD`/`REG_GET_FIELD`.
- Do not normalize spelling in generated names without auditing consumers. For example, names such as `FUNCTINO_ID` appear to preserve hardware database spelling and may be referenced literally.
- Interrupt enable/status/ack fields are easy to confuse because they share similar bit positions under different registers. Using an `*_ACK_MASK` where an `*_EN_MASK` is expected can acknowledge rather than enable an interrupt.
- Ring pointer/base/size fields are repeated across decode, encode, output, and numbered UVD rings. Copying one ring's field names into another ring path can compile but program the wrong queue.
- Clock-gating and soft-reset fields have high runtime impact. Incorrect masks in `UVD_CGC_*`, `UVD_SUVD_CGC_*`, `JPEG_CGC_*`, or `UVD_SOFT_RESET*` can leave hardware blocked, ungated, or reset unexpectedly.
- Power/DPG fields such as `UVD_POWER_STATUS`, `UVD_PGFSM_*`, and `UVD_DPG_PAUSE` are used in wait loops and state transitions. A wrong mask can cause timeouts or false readiness.
- The include guard opens in this chunk but closes after line 2544. This range is not a standalone compilable header slice.
- The requested range splits `UVD_RB_ARB_CTRL`. Chunk-local validators must allow the missing `RBC_DIS`, `FWOFLD_DROP`, `FWOFLD_DIS`, and `FAST_PATH_EN` masks to be supplied by the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2544 contain the remainder of `UVD_RB_ARB_CTRL` and additional VCN field definitions such as context index/data, CXW interrupt fields, VCPU controls, LMI controls/status, RBC ring controls, cache BARs, RAS status, and the closing `#endif`.
- Consumers in `vcn_v2_5.c` reference many registers whose masks are outside this chunk, including several LMI, RBC, VCPU, and RAS fields. Full behavioral coverage of VCN 2.5 requires later chunks of this same header.
- Absolute register addresses cannot be resolved from this chunk alone. They require `vcn_2_5_offset.h` plus SOC15 base-index/address logic.
- The authoritative generator or hardware register database is not present in this chunk, so unusual spellings, reserved gaps, repeated field shapes, and full-width masks cannot be independently validated here.
- The exact semantics of some field values, especially status encodings and command values, are defined by hardware/firmware contracts and consuming driver code rather than by this shift/mask header itself.

# Chunk Research: chunk_e9e39746a578_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 4722-7088

## Scope

This chunk is a middle slice of the generated MMHUB 1.8.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The visible API consists of register field metadata in the generated AMD style: `REGISTER__FIELD__SHIFT` gives a field low-bit position, and `REGISTER__FIELD_MASK` gives the corresponding packed mask. Consumers combine these macros with matching register address constants from `mmhub_1_8_0_offset.h` and common AMDGPU register helpers.

## APIs And Data Defined

The chunk exports bitfield definitions for MMHUB DAGB register blocks, primarily the tail of DAGB2 write-side controls, the full visible DAGB3 decoder block, and the beginning of DAGB4 read-client controls:

- DAGB2 write address/data throttling and timing: the range starts inside `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`, then defines `DAGB2_WR_ADDR_DAGB_MAX_BURST1`, `DAGB2_WR_ADDR_DAGB_LAZY_TIMER1`, `DAGB2_WR_DATA_DAGB`, and the `DAGB2_WR_DATA_DAGB_MAX_BURST*` and `DAGB2_WR_DATA_DAGB_LAZY_TIMER*` client fields.
- DAGB2 write virtual-channel and credit controls: `DAGB2_WR_VC0_CNTL` through `DAGB2_WR_VC7_CNTL`, `DAGB2_WR_CNTL_MISC`, `DAGB2_WR_TLB_CREDIT`, `DAGB2_WR_DATA_CREDIT`, `DAGB2_WR_MISC_CREDIT`, `DAGB2_WR_OSD_CREDIT_CNTL1/2`, and `DAGB2_WR_ATOMIC_FIFO_CREDIT_CNTL1`.
- DAGB2 status, diagnostics, and instrumentation: write-client pending vectors, delay selection, global misc controls, fatal-error control/clear/status registers, FIFO and credit-full status, three performance counter config blocks, result control, and `DAGB2_L1TLB_REG_RW`.
- The `aid_mmhub_dagb_dagbdec3` block begins at line 5286. It defines `DAGB3_RDCLI0` through `DAGB3_RDCLI15`, read-side DAGB control, GMI, address DAGB, output burst/timer, read clock-gating controls, per-client read address burst/timer controls, `DAGB3_RD_VC0_CNTL` through `DAGB3_RD_VC7_CNTL`, read credit controls, and read-client pending vectors.
- The same DAGB3 block defines `DAGB3_WRCLI0` through `DAGB3_WRCLI15`, write-side DAGB control, GMI, address DAGB, output burst/timer, write clock-gating controls, per-client write address/data burst/timer controls, `DAGB3_WR_VC0_CNTL` through `DAGB3_WR_VC7_CNTL`, write credit controls, write-client pending vectors, delay controls, misc controls, fatal-error registers, FIFO/credit status, performance counters, and `DAGB3_L1TLB_REG_RW`.
- The `aid_mmhub_dagb_dagbdec4` block starts at line 7033. This chunk includes complete `DAGB4_RDCLI0` and `DAGB4_RDCLI1` field definitions and only the first twelve `DAGB4_RDCLI2` definitions.

The repeated families are intentional hardware-instance APIs. Client fields commonly pack eight 4-bit values per register (`CLIENT0`-`CLIENT7` or `CLIENT8`-`CLIENT15`), virtual-channel controls repeat the same layout for `VC0`-`VC7`, and read/write client controls repeat the same layout for `RDCLI0`-`RDCLI15` and `WRCLI0`-`WRCLI15`.

## Control Flow

There is no runtime control flow in this chunk. The macros affect runtime behavior indirectly when driver code builds or decodes MMIO register values.

Typical consuming flow:

1. MMHUB 1.8 code includes `mmhub_1_8_0_offset.h` for register addresses and `mmhub_1_8_0_sh_mask.h` for field layouts.
2. Driver code uses AMDGPU helpers or direct mask/shift operations to assemble a 32-bit value for a DAGB register.
3. The value is written to hardware, or a status register is read and decoded with the corresponding masks.

The hardware behavior described by this range is arbitration and buffering rather than CPU-side branching: client-to-virtual-channel mapping, urgency thresholds, bandwidth windows, max/min bandwidth enables, outstanding request limits, TLB/data/read-return/OSD/atomic FIFO credits, clock-gating hysteresis/overrides, fatal-error capture, pending-status vectors, and performance-counter selection.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state in the MMHUB DAGB blocks:

- `RDCLI*` and `WRCLI*` fields assign clients to virtual channels and tune urgency, bandwidth, and outstanding-depth behavior.
- `*_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, and `*_DATA_DAGB` fields enable DAGB logic, configure jump-ahead/self-init behavior, identify the block with `WHOAMI`, set bandwidth windows, and tune GMI/EA burst and lazy-timer behavior.
- `*_CGTT_CLK_CTRL`, `L1TLB_*_CGTT_CLK_CTRL`, and `ATCVM_*_CGTT_CLK_CTRL` fields describe clock-gating delay, hysteresis, light-sleep override, and software override controls.
- Credit registers describe hardware resource pools for TLBs, data bursts, read returns, OSD paths, atomics, IO/GMI, and deadlock-related virtual channels.
- Pending, FIFO-empty/full, and credit-full fields expose hardware status vectors.
- Fatal-error status registers capture validity, client ID, address low/high bits, tags, VF/VFID, address space/IO/size/debug/fatal-error-delivered flags, unit ID, operation, security level, snoop/invalidate/NACK/RO/memlog/EOP attributes, and related transaction metadata.
- Performance counter registers expose low/high counter bits, compare value, counter selection ranges, mode, enable/clear controls, trigger controls, global clear, and stop-on-saturate behavior.
- `L1TLB_REG_RW` exposes control bits for L1 TLB register read/write, VMID exception interrupt control, write-data parity checking, read-return check disablement, and a broad reserved mask.

Incorrect constants here would not corrupt local C memory, but they can silently program or decode the wrong hardware bitfield in MMHUB arbitration, credit, clock, error, or performance state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` directly includes both `mmhub/mmhub_1_8_0_offset.h` and `mmhub/mmhub_1_8_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h` supplies the matching `reg...` address and base-index constants. This chunk supplies only shifts and masks.
- AMDGPU register helper macros depend on the exact generated naming pattern. Token-pasting helpers expect `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings to remain stable.
- Similar DAGB register families appear in adjacent MMHUB generations, but this header is ASIC-specific generated contract data. Values should not be inferred from other generations when maintaining MMHUB 1.8.0.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a shift or mask can alter an unrelated hardware field while still compiling cleanly.
- Macro names are part of the API. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Repeated layouts must remain aligned across instances. `DAGB3_RDCLI0`-`15`, `DAGB3_WRCLI0`-`15`, `DAGB3_RD_VC0`-`7`, and `DAGB3_WR_VC0`-`7` compile independently, so copy/paste drift across one instance would be hard to detect from C type checking.
- Several fields intentionally occupy high bits or full-word masks, such as `*_PERFCOUNTER_LO__COUNTER_LO_MASK` and large fatal-address/status masks. Consumers must use unsigned 32-bit register semantics and avoid sign-sensitive assumptions around `0x80000000L` and `0xFFFFFFFFL`-style masks.
- Status and clear registers have different access semantics in hardware, but this header only names bit positions. Driver code must know which fields are write-one-to-clear, read-only, sticky, or reserved from the hardware spec or surrounding implementation.
- The range starts and ends mid-register-family. Completeness checks must include neighboring chunks before deciding a register block is missing fields.
- This is generated-style data; manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 4722 contain the beginning of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`, including the `CLIENT0`-`CLIENT3` shift and mask entries. This chunk starts with the remaining `CLIENT4`-`CLIENT7` masks.
- Earlier lines also contain the beginning of the DAGB2 read-side and write-side blocks, including DAGB2 write control registers before `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`.
- Lines after 7088 complete `DAGB4_RDCLI2` by adding the remaining masks for `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`, then continue through the rest of the DAGB4 decoder block.
- The full header include guard, license, earlier address blocks, later address blocks, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses are not present in this file; they must be resolved through `mmhub_1_8_0_offset.h`.
- The concrete programming paths that set these DAGB credit, arbitration, clock-gating, fatal-error, and performance-counter fields are outside this chunk, principally in MMHUB implementation code and common AMDGPU register helper code.

# Chunk Research: chunk_c4baf2ff3004_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 30836-33187

## Scope

This chunk is part of a generated AMD MMHUB 9.4.1 shift/mask header. It exports C preprocessor constants for hardware register fields, using the generated patterns `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, variables, branches, or runtime algorithms in this range; the API is the macro namespace consumed by AMDGPU register programming code.

The chunk starts inside the `DAGB7_RDCLI10` definition: the first visible fields are `URG_HIGH` through `MAX_OSD`, and the earlier `VIRT_CHAN` and `CHECK_TLB_CREDIT` shift definitions are in the previous chunk. It ends inside `MMEA5_GMI_WR_PRI_QUANT_PRI1`, after `GROUP0/1/2_THRESHOLD__SHIFT`; the remaining shift and mask macros for that register continue after the requested range.

## APIs And Register Families

The first large section covers `mmhub_dagb_dagbdec7` register fields for DAGB instance 7:

- Read client controls: the tail of `DAGB7_RDCLI10`, complete `DAGB7_RDCLI11` through `DAGB7_RDCLI15`, `DAGB7_RD_CNTL`, `DAGB7_RD_GMI_CNTL`, `DAGB7_RD_ADDR_DAGB`, output DAGB max-burst/lazy-timer maps, read clock-gating controls, read address DAGB client maps, `DAGB7_RD_VC0_CNTL` through `DAGB7_RD_VC7_CNTL`, read miscellaneous credit controls, read TLB credits, and read pending-status bitmaps.
- Write client controls: `DAGB7_WRCLI0` through `DAGB7_WRCLI15`, `DAGB7_WR_CNTL`, `DAGB7_WR_GMI_CNTL`, `DAGB7_WR_ADDR_DAGB`, output DAGB maps, write clock-gating controls, write address/data DAGB maps, `DAGB7_WR_VC0_CNTL` through `DAGB7_WR_VC7_CNTL`, write miscellaneous credit controls, TLB/data/misc credits, write pending-status bitmaps, DBUS pending bitmaps, and GPU snoop override masks.
- DAGB-wide state: `DAGB7_DAGB_DLY`, `DAGB7_CNTL_MISC`, `DAGB7_CNTL_MISC2`, FIFO empty/full status, read/write credit-full status, performance counter low/high data, three performance counter config registers, performance result control, and `DAGB7_RESERVE0` through `DAGB7_RESERVE13`.

The second section starts the `mmhub_ea_mmeadec5` address block at line 32303 and covers MMEA5 DRAM/GMI arbitration fields:

- DRAM client-to-group maps: `MMEA5_DRAM_RD_CLI2GRP_MAP0/1` and `MMEA5_DRAM_WR_CLI2GRP_MAP0/1`, each packing 16 two-bit client group fields across the two registers.
- DRAM group-to-VC and latency behavior: `MMEA5_DRAM_RD_GRP2VC_MAP`, `MMEA5_DRAM_WR_GRP2VC_MAP`, `MMEA5_DRAM_RD_LAZY`, `MMEA5_DRAM_WR_LAZY`, read/write CAM controls, page burst, age priority, queuing priority, fixed priority, urgency priority, and quantized priority threshold registers.
- GMI equivalents: `MMEA5_GMI_RD_CLI2GRP_MAP0/1`, `MMEA5_GMI_WR_CLI2GRP_MAP0/1`, GMI group-to-VC maps, lazy controls, CAM controls, page burst, age/queuing/fixed/urgency controls, 32-bit per-CID urgency masking for read and write, and read quantized priority thresholds through the visible start of write quantized priority 1.

Most fields are packed into 32-bit registers with small masks: two-bit client group mappings, three-bit group-to-VC mappings, four-bit VC/client burst and lazy fields, five- or six-bit credit fields, one-bit enables/status flags, and full-width status masks such as `0xFFFFFFFFL`.

## Control Flow

There is no executable control flow. The effective external flow is:

1. Driver code includes this generated mask header with the paired `mmhub_9_4_1_offset.h` register-address header.
2. Code constructs or decodes 32-bit register values by shifting field values by the `__SHIFT` macro and constraining them with the paired `_MASK` macro.
3. Register access helpers write or read the actual MMIO offsets named `mmDAGB7_*` or `mmMMEA5_*`.

All sequencing requirements, such as when to change DAGB arbitration, when clock-gating overrides are legal, or how to sample performance counters, are external to this header.

## State Modeled

No C state is stored here. The macros describe hardware state for:

- DAGB7 read/write client routing to virtual channels, TLB-credit checking, urgency thresholds, bandwidth min/max controls, OSD limiting, and max outstanding settings.
- DAGB7 VC-level storage/EA credits, max/min bandwidth limits, OSD limits, TLB credits, pool credits, DBUS/data credits, FIFO/credit status, and pending request bitmaps.
- DAGB7 clock-gating/tile-level controls through `*_CGTT_CLK_CTRL`, including on-delay, off-hysteresis, soft-stall override, and low-power-state override bits.
- DAGB7 performance counter configuration and readback.
- MMEA5 DRAM and GMI arbitration: client-to-group assignment, group-to-VC mapping, lazy timing, CAM behavior, page burst, aging, fixed/queued/urgency priority, quantized priority thresholds, and per-CID urgency masking.

The companion default header gives reset defaults for the same names, for example `mmDAGB7_RDCLI10_DEFAULT`, `mmDAGB7_WRCLI0_DEFAULT`, `mmDAGB7_PERFCOUNTER*_DEFAULT`, `mmMMEA5_DRAM_*_DEFAULT`, and `mmMMEA5_GMI_*_DEFAULT`, but those defaults are not defined in this chunk.

## Dependencies

Primary dependencies are the surrounding generated MMHUB register headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` provides offsets and base indices such as `mmDAGB7_RDCLI10` at `0x310a`, `mmDAGB7_WRCLI0` at `0x312c`, `mmDAGB7_PERFCOUNTER_LO/HI` and `mmDAGB7_PERFCOUNTER*_CFG`, `mmMMEA5_DRAM_RD_CLI2GRP_MAP0`, and `mmMMEA5_GMI_WR_PRI_QUANT_PRI1`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` provides reset/default values for the same `mmDAGB7_*` and `mmMMEA5_*` registers.
- AMDGPU register helper macros such as the SOC15 register-field helpers rely on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Neighboring chunks of this same file provide the incomplete beginning and end of the boundary registers, plus earlier DAGB7 read-client fields and later MMEA5 address-normalization/arbitration fields.

## Risks

- These constants are hardware ABI. A wrong shift or mask can silently program the wrong MMHUB bit, affecting memory routing, arbitration fairness, credit accounting, clock gating, cache/TLB-related flow control, or performance counter interpretation.
- The chunk boundaries split two registers. Isolated review cannot validate full `DAGB7_RDCLI10` or full `MMEA5_GMI_WR_PRI_QUANT_PRI1` definitions.
- Repeated families differ only by instance, direction, client index, VC index, or DRAM/GMI prefix. Mechanical edits can easily cross-wire read/write, DRAM/GMI, address/data, or VC/client fields while still compiling.
- Packed fields require callers to preserve unrelated bits during read-modify-write operations. This header supplies masks but does not enforce RMW safety.
- Full-width status masks such as pending, FIFO, reserve, and performance counter fields must be treated as 32-bit register values; signed-width or host-width assumptions in consumers would be a caller-side bug.
- Clock-gating override and soft-stall bits can affect power and liveness if used outside the expected hardware sequencing.
- Priority, urgency, and credit defaults visible in the default header imply tuned hardware policy. Arbitrary changes in consumers can cause starvation, throughput loss, or latency regressions.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `DAGB7_RDCLI10`, especially `VIRT_CHAN__SHIFT` and `CHECK_TLB_CREDIT__SHIFT`, and for earlier `DAGB7_RDCLI0` through `DAGB7_RDCLI9`.
- Previous context: likely contains the `mmhub_dagb_dagbdec7` address block marker and the beginning of the DAGB7 register group.
- Next chunk: needed to complete `MMEA5_GMI_WR_PRI_QUANT_PRI1` with `GROUP3_THRESHOLD__SHIFT` and all four threshold masks, then continue `MMEA5_GMI_WR_PRI_QUANT_PRI2/3` and later MMEA5 registers.
- Runtime semantics for valid field values, update ordering, side effects, and hardware reset behavior are not present in this shift/mask header; they must be resolved from the hardware spec, generated metadata, companion offset/default headers, and AMDGPU MMHUB programming code.

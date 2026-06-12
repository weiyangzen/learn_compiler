# Chunk Research: chunk_d67b53f4e878_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 2369-4726

## Scope

This chunk is a generated-style C preprocessor slice from the AMD MMHUB 9.4.1 shift/mask register header. It contains register field metadata only: comments and `#define` constants, with no functions, structs, enums, includes, executable statements, or include-guard boundaries visible in this range.

The range defines 2,186 macros: 1,092 `__SHIFT` constants and 1,094 `_MASK` constants. The imbalance is caused by chunk boundaries: the range starts after several `DAGB1_RD_CNTL_MISC` shift definitions but includes their mask definitions, and it ends at the first `DAGB2_WR_VC2_CNTL` shift definition before the rest of that register's fields.

## APIs And Data Defined

The public API in this slice is the macro naming contract `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code and register helper macros can token-paste register and field names into these definitions, so exact spelling and numeric values are part of the hardware-facing ABI for this source tree.

The first section completes part of the `mmhub_dagb_dagbdec1` address block for `DAGB1`:

- Read-side tail fields for `DAGB1_RD_CNTL_MISC`, including pool credits, legacy coherency-control mode bits, `UTCL2_CID`, and read-return FIFO credits, followed by `DAGB1_RD_TLB_CREDIT`.
- Read pending/status masks for `DAGB1_RDCLI_ASK_PENDING`, `GO_PENDING`, `GBLSEND_PENDING`, `TLB_PENDING`, `OARB_PENDING`, and `OSD_PENDING`.
- Write client controls `DAGB1_WRCLI0` through `DAGB1_WRCLI15`, each using the repeated client field layout for virtual channel, TLB-credit checking, urgency thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD.
- Write global controls for `DAGB1_WR_CNTL`, `DAGB1_WR_GMI_CNTL`, write address/data/output DAGB configuration, max-burst and lazy-timer client tables, and CGTT clock-control registers for write, L1TLB write, and ATCVM write paths.
- Write virtual-channel controls `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL`, with storage/EA credit, max/min bandwidth, OSD limiter, and max OSD fields.
- Write credit, pending, GPU snoop override, delay, miscellaneous control, FIFO status, credit-full status, performance counter, and reserve registers for `DAGB1`.

The second section begins the `mmhub_dagb_dagbdec2` address block for `DAGB2`:

- Read client controls `DAGB2_RDCLI0` through `DAGB2_RDCLI15`, using the same per-client field layout as the visible `DAGB1_WRCLI*` block.
- Read global controls, GMI controls, read address/output DAGB max-burst and lazy-timer tables, read CGTT clock controls, L1TLB/ATCVM read clock controls, and read virtual-channel controls `DAGB2_RD_VC0_CNTL` through `DAGB2_RD_VC7_CNTL`.
- `DAGB2_RD_CNTL_MISC`, `DAGB2_RD_TLB_CREDIT`, and read pending/status registers.
- Write client controls `DAGB2_WRCLI0` through `DAGB2_WRCLI15`, followed by write control, GMI, address/output/data DAGB, max-burst and lazy-timer tables, and write-side CGTT clock-control registers.
- Write virtual-channel controls `DAGB2_WR_VC0_CNTL` and `DAGB2_WR_VC1_CNTL`, plus the first field of `DAGB2_WR_VC2_CNTL`.

The repeated field layouts are significant. Per-client `RDCLI`/`WRCLI` registers pack 3-bit `VIRT_CHAN`, single-bit credit check and enable flags, 4-bit urgency thresholds, 8-bit max bandwidth, 3-bit min bandwidth, and 6-bit max OSD. VC control registers use storage and EA credit fields plus bandwidth/OSD limiter fields. Client max-burst and lazy-timer tables pack eight 4-bit client fields per register.

## Control Flow

There is no local runtime control flow. The file does not branch, loop, call functions, or access memory. These constants influence control flow only indirectly when compiled into AMDGPU MMIO programming, register decode, debug, or validation paths.

Typical consuming flow is:

1. `mmhub_v9_4.c` includes `mmhub/mmhub_9_4_1_offset.h`, `mmhub/mmhub_9_4_1_sh_mask.h`, and `mmhub/mmhub_9_4_1_default.h`.
2. AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15-style field metadata macros combine a register name and field name with the generated `__SHIFT` and `_MASK` constants.
3. Runtime code reads, writes, or decodes the matching MMIO register address from the offset header using the field layout from this header.

The hardware behaviors represented here are DAGB client arbitration, routing, credit accounting, clock-gating controls, pending/busy status, GPU snoop override, FIFO/credit status, and performance-counter selection/result controls. The behavior itself is implemented by hardware and by driver users outside this header.

## State And Data Effects

This chunk declares no mutable C state and performs no reads or writes. Its practical state effect is contractual: it describes how MMHUB 9.4.1 DAGB register values are packed into 32-bit fields.

The hardware state represented in this range includes:

- DAGB1 read miscellaneous credits and TLB credits.
- DAGB1 and DAGB2 per-client read/write QoS state, including virtual channel assignment, urgency thresholds, max/min bandwidth, TLB-credit checking, and OSD limiting.
- DAGB1 and DAGB2 DAGB max-burst and lazy-timer scheduling tables for output, address, and write-data paths.
- DAGB1 and DAGB2 CGTT clock-gating timing, hysteresis, override, and disable/enable fields for DAGB, L1TLB, and ATCVM paths.
- DAGB1 write credit pools and pending status, plus DAGB2 read pending status.
- DAGB1 global miscellaneous control, FIFO empty/full status, credit-full status, performance counters, and reserve registers.

Incorrect values in these macros would not alter local process state directly, but they can cause downstream code to program or decode the wrong hardware bits. In this chunk, that could affect request priority, bandwidth throttling, outstanding request limits, clock gating, credit accounting, GPU snoop behavior, or diagnostic counter reporting.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` directly includes this shift/mask header together with the matching MMHUB 9.4.1 offset and default headers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies the matching `mmDAGB1_*` and `mmDAGB2_*` register addresses and base-index constants. This chunk only supplies bit positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values for many of the visible `DAGB1_*` and `DAGB2_*` registers.
- AMDGPU register helper macros depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling pattern.
- Sibling MMHUB generations contain similar `DAGB` layouts, but the MMHUB 9.4.1 values must remain generation-specific and paired with the 9.4.1 offset/default headers.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit shift or mask error can silently alter adjacent hardware fields.
- Macro names are API. Renaming fields or registers can break token-pasting users even when numeric values are unchanged.
- The shift/mask header must be used with the matching MMHUB 9.4.1 offset header. Mixing field definitions with another ASIC generation can compile cleanly while programming the wrong hardware contract.
- Repeated layouts must stay aligned across clients, VC instances, and DAGB instances. A generation or copy/paste drift in one of `DAGB1_WRCLI*`, `DAGB2_RDCLI*`, `DAGB2_WRCLI*`, or `*_VC*_CNTL` would be hard to detect from C type checking.
- Dense client tables such as `*_MAX_BURST0/1` and `*_LAZY_TIMER0/1` pack eight 4-bit client fields per register. Missing or shifted client entries would affect all higher client slots in that register.
- Status/pending and FIFO/credit-full masks are often full-width or dense bitmaps. Consumers need the paired hardware documentation or offset/default headers to interpret which client or subunit each bit represents.
- Manual edits are high risk because this file is generated hardware contract data. Regeneration or comparison with authoritative register specifications is safer than hand modification.

## Unresolved Cross-Chunk References

- The chunk starts inside `DAGB1_RD_CNTL_MISC`. Lines before 2369 contain the beginning of that register's shift definitions and the preceding `DAGB1_RD_VC7_CNTL` block.
- Earlier chunks contain the start of the `mmhub_dagb_dagbdec1` block, including `DAGB1_RDCLI*`, read global controls, read DAGB tables, read CGTT clock controls, and `DAGB1_RD_VC0_CNTL` through `DAGB1_RD_VC7_CNTL`.
- This chunk begins the `mmhub_dagb_dagbdec2` block at line 3387, but only covers it through the first `DAGB2_WR_VC2_CNTL` shift macro.
- Lines after 4726 complete `DAGB2_WR_VC2_CNTL`, continue through `DAGB2_WR_VC3_CNTL` to `DAGB2_WR_VC7_CNTL`, and then define later `DAGB2` write credits, pending/status, miscellaneous, FIFO, performance counter, and reserve fields.
- The register addresses, default values, and all runtime programming paths for these fields are outside this chunk.

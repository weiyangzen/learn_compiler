# Chunk Research: chunk_39b1e3c71f7c_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 11756-14073

## Scope

This chunk is part of a generated AMDGPU MMHUB 1.8.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, storage definitions, or executable code. The visible API is the set of `#define` names for register fields, following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a 32-bit `L` literal.

The chunk begins in the middle of the `MMEA1_IO_WR_CLI2GRP_MAP0` register field list, continues through many `MMEA1` IO arbitration, SDP, error-status, DSM, clock-gating, EDC, and miscellaneous registers, then switches at line 12770 to `addressBlock: aid_mmhub_ea_mmeadec2` and defines the first large portion of `MMEA2` DRAM/GMI/IO arbitration masks through most of `MMEA2_IO_WR_PRI_URGENCY_MASKING`.

## APIs And Register Groups

The exported macro surface in this chunk covers these visible groups:

- `MMEA1_IO_*`: client-to-group mapping for write clients, combine-flush timers, IO group burst limits, read/write priority aging, queuing, fixed priority, urgency coefficients/modes, per-client urgency masking, and quantized priority thresholds.
- `MMEA1_SDP_*`: DRAM/GMI arbiter policy, final SDP arbiter limits, per-target priority controls, tag/response credits, tag and VC reserve registers, request control overrides, miscellaneous request/error behavior, and latency sampling.
- `MMEA1_PERFCOUNTER*`: performance counter low/high result fields and configuration fields for event selection and counter enablement.
- `MMEA1_UE_ERR_STATUS_*` and `MMEA1_CE_ERR_STATUS_*`: uncorrectable and correctable error status fields, including valid flags, captured address bits, memory ID, ECC/poison bits, error-info payload, and error counters.
- `MMEA1_DSM_*`: data storage memory or diagnostic memory control fields for irritator data, single-write enablement, error injection enablement, delay selection, and global inject delay across DRAM, GMI, IO, return-tag, page, command, data, and MAM memories.
- `MMEA1_CGTT_CLK_CTRL`, `MMEA1_EDC_MODE`, `MMEA1_ERR_STATUS`, `MMEA1_MISC2`, and `MMEA1_MISC_AON`: clock-gating/soft override fields, EDC mode flags, fatal/error interrupt handling, request blocking/throttling, CSGROUP swap controls, and link-manager always-on hysteresis fields.
- `MMEA2_DRAM_*`: read/write client-to-group maps for CIDs 0-31, group-to-VC maps, lazy timing controls, CAM controls, page burst settings, and read/write priority aging, queuing, fixed, urgency, and quantized priority registers.
- `MMEA2_GMI_*`: the same broad arbitration and priority field families for the GMI path, including per-client urgency masking.
- `MMEA2_IO_*`: IO read/write client-to-group maps, combine-flush controls, group burst limits, and read/write priority controls through the `MMEA2_IO_WR_PRI_URGENCY_MASKING__CID29_MASK_MASK` field at the chunk boundary.

The repeated register families expose regular bit layouts. Client-to-group maps use two bits per client, with CIDs 0-15 in `MAP0` and CIDs 16-31 in `MAP1`. Per-client urgency masking uses one bit per CID across a full 32-bit register. Group priority and quantized priority registers pack four groups into 3-, 4-, or 8-bit fields depending on the register family. SDP VC reserve and tag reserve registers split VC0-VC7 across low/high reserve registers.

## Control Flow

There is no runtime control flow in this chunk. Its "flow" is compile-time inclusion: downstream driver code includes this header, then uses the macros to construct, mask, shift, or decode MMHUB register values. The source ordering follows the hardware register-map order rather than an algorithm:

1. Finish the `MMEA1_IO_WR_CLI2GRP_MAP0` macro set inherited from the previous chunk.
2. Define the rest of the `MMEA1` IO arbitration and SDP-related register fields.
3. Define `MMEA1` status, error, DSM, clock-gating, and miscellaneous register fields.
4. Start a new address block for `aid_mmhub_ea_mmeadec2`.
5. Define `MMEA2` DRAM, then GMI, then IO arbitration and priority register fields.
6. Stop mid-register in `MMEA2_IO_WR_PRI_URGENCY_MASKING`; the final CID30/CID31 mask definitions continue in the next chunk.

## State And Data Model

The only state represented here is hardware state encoded in MMHUB memory-mapped registers. The macros define how callers address individual bit fields inside 32-bit registers:

- Arbitration state: client-to-group assignment, group-to-VC routing, burst limits, lazy timers, CAM policy, fixed/aging/queuing/urgency priority coefficients, quantized thresholds, and combine-flush timers.
- SDP resource state: credits, tag reserves, VC reserves, DRAM/GMI/IO priority fields, request pass/write/atomic overrides, request-chain overrides, block levels, and request blocking/throttle status.
- Error state: status valid bits, address valid bits, captured address fields, memory identifiers, ECC/poison flags, fatal/error interrupt controls, busy-on-error controls, and correctable/uncorrectable counters.
- Diagnostic/injection state: DSM irritator data, single-write toggles, error-injection enablement, inject delay selection, and MAM memory controls.
- Power/clock and misc state: CGTT delay/hysteresis fields, soft stall/override fields, LS override, EDC behavior, link-manager hysteresis, CSGROUP swapping, and request-blocked flags.

These definitions do not allocate memory or hold software state. They are constants consumed by register access helpers elsewhere in the AMDGPU driver stack.

## Dependencies

This chunk depends on surrounding generated register headers for a complete usable MMHUB register interface:

- The paired offset/address header for MMHUB 1.8.0 is needed to know each register's address; this `*_sh_mask.h` file only provides field shifts and masks.
- Earlier chunks provide the header guard, copyright/license, previous address blocks, and the beginning of `MMEA1_IO_WR_CLI2GRP_MAP0`.
- Later chunks provide the remainder of `MMEA2_IO_WR_PRI_URGENCY_MASKING`, further `MMEA2` registers, and the final `#endif`.
- Downstream code likely depends on AMDGPU register helpers such as bitfield composition, `REG_SET_FIELD`-style macros, and MMIO read/write paths, but those consumers are outside this chunk.

There are no included headers, function calls, or type dependencies in the visible range.

## Risks And Edge Cases

- Because this is generated hardware metadata, hand-editing one shift or mask can silently program the wrong MMHUB bit field. The regular two-bit, one-bit, 3-bit, 4-bit, 6-bit, 7-bit, and 8-bit packing patterns should be preserved exactly.
- The chunk starts and ends inside logical register definitions. Any per-file merge must combine adjacent chunks before judging whether `MMEA1_IO_WR_CLI2GRP_MAP0` or `MMEA2_IO_WR_PRI_URGENCY_MASKING` is complete.
- Many register families repeat nearly identical layouts across DRAM, GMI, IO, read, write, `MMEA1`, and `MMEA2`. Copy/paste or generation drift could produce valid-looking macro names with wrong bit positions; consumers would compile successfully but operate on incorrect hardware fields.
- Some fields are status/clear/control bits in the same register, such as error status and request-blocking registers. Using these masks without the matching hardware programming sequence from other driver code may have side effects such as clearing status or enabling interrupts.
- Masks use `L`-suffixed integer constants. This matches the generated AMD style, but consumers should avoid assumptions about signedness beyond normal 32-bit register usage.
- Reserved-field masks are exported for several error/status registers. Treating reserved fields as writable configuration fields could be unsafe unless the hardware programming guide explicitly allows it.

## Unresolved Cross-Chunk References

- `MMEA1_IO_WR_CLI2GRP_MAP0__CID0_GROUP__SHIFT` through `CID4_GROUP__SHIFT` precede line 11756 and must be read from chunk 0005.
- The complete file-level purpose, header guard closure, and any remaining MMHUB address blocks require chunks 0001-0005 and 0007-0010.
- The `MMEA2_IO_WR_PRI_URGENCY_MASKING` register is incomplete in this chunk: `CID30_MASK_MASK` and `CID31_MASK_MASK` appear after line 14073 in chunk 0007.
- Register offsets, reset values, access permissions, and semantic descriptions are not present in this `*_sh_mask.h` chunk; they must be resolved from paired generated offset headers, hardware documentation, and AMDGPU call sites.

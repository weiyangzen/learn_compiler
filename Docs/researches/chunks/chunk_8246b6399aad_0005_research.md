# Chunk Research: chunk_8246b6399aad_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 9440-11794

## Scope

This chunk is a middle slice of the generated AMD MMHUB 1.7 shift/mask header. It contains C preprocessor constants only: `#define` entries for register field shift positions and masks. There are no functions, structs, enums, typedefs, inline helpers, conditionals, or executable statements in the requested range.

The visible range covers the end of the `DAGB5` block and the start of the `mmhub_ea_mmeadec0` address block. The chunk begins inside the `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0` field list, continues through read/write DAGB5 client, virtual-channel, credit, pending, error, FIFO, and performance-counter fields, then switches at line 10749 to `MMEA0` memory/EA decoder fields for DRAM and GMI request grouping, prioritization, and address normalization. The final line is only the comment for `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG`; that register's field macros begin in the next chunk.

Within lines 9440-11794, there are 2,181 visible `#define` lines across 171 register-name groups. The visible macro split is 1,090 `__SHIFT` definitions and 1,091 `_MASK` definitions; the one-extra mask is caused by the chunk starting after an omitted `CLIENT0__SHIFT` from the previous line range. Prefix counts are 1,205 `DAGB5_*` macros and 976 `MMEA0_*` macros.

## APIs And Data Defined

The API surface is the generated macro namespace consumed by AMDGPU register access code and register-table initializers. Each field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, with values written as long integer constants such as `0x0000000FL`.

Major visible `DAGB5` register families:

- Read DAGB address controls and timing: tail of `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`, `DAGB5_RD_ADDR_DAGB_MAX_BURST1`, and `DAGB5_RD_ADDR_DAGB_LAZY_TIMER1`.
- Read virtual-channel controls: `DAGB5_RD_VC0_CNTL` through `DAGB5_RD_VC7_CNTL`, each exposing storage/EA credits, max/min bandwidth enable/value fields, OSD limiter enable, and max OSD.
- Read side miscellaneous and credit state: `DAGB5_RD_CNTL_MISC`, `DAGB5_RD_TLB_CREDIT`, `DAGB5_RD_RDRET_CREDIT_CNTL`, `DAGB5_RD_RDRET_CREDIT_CNTL2`, plus busy/pending bitmaps for ask/go/global-send/TLB/OARB/OSD.
- Write clients: `DAGB5_WRCLI0` through `DAGB5_WRCLI15`, each mapping virtual channel, TLB-credit checking, high/low urgency, bandwidth limits, OSD limiter, and max OSD fields.
- Write DAGB and output controls: `DAGB5_WR_CNTL`, `DAGB5_WR_GMI_CNTL`, `DAGB5_WR_ADDR_DAGB`, `DAGB5_WR_OUTPUT_DAGB_MAX_BURST`, `DAGB5_WR_OUTPUT_DAGB_LAZY_TIMER`, and write-side clock-gating controls for `DAGB5_WR`, `DAGB5_L1TLB_WR`, and `DAGB5_ATCVM_WR`.
- Write address/data DAGB client timing: max-burst and lazy-timer groups for clients 0-15 on address and data paths, plus `DAGB5_WR_DATA_DAGB`.
- Write virtual-channel controls: `DAGB5_WR_VC0_CNTL` through `DAGB5_WR_VC7_CNTL`, mirroring the read VC field shape.
- Write-side credit and pending state: TLB, data, miscellaneous, OSD, atomic FIFO, snoop override/value, and pending bitmaps including DBUS ask/go.
- Diagnostics and global status: `DAGB5_DAGB_DLY`, `DAGB5_CNTL_MISC`, `DAGB5_CNTL_MISC2`, fatal-error control/clear/status registers, FIFO empty/full, write/read credit full masks, three performance counter configuration registers, result control, `DAGB5_L1TLB_REG_RW`, and four reserve registers.

Major visible `MMEA0` register families:

- DRAM and GMI client-to-group maps: `*_CLI2GRP_MAP0` maps CIDs 0-15 and `*_CLI2GRP_MAP1` maps CIDs 16-31 using 2-bit group fields. Separate read and write maps exist for DRAM and GMI.
- DRAM and GMI group-to-virtual-channel maps: `*_GRP2VC_MAP` maps groups 0-3 to 3-bit VC values, again split by read/write and DRAM/GMI.
- Request accumulation and laziness: `*_LAZY` registers provide per-group delay plus request accumulation threshold, timeout, and idle maximum fields.
- CAM and page burst controls: `*_CAM_CNTL` defines depth, reorder limit, refill-chain, and page-based chaining fields; page-burst registers define read/write low/high burst limits.
- Priority calculation controls: age, queuing, fixed, urgency, urgency masking, and quantitative priority threshold registers for DRAM and GMI read/write paths.
- Address normalization: base/limit/offset registers for normal ranges 0-3 and mega ranges 0-1 define validity, legacy MMIO hole enable, interleave channel/die/socket/address selection, base/limit address, destination fabric ID, and high-address offset fields.
- Address-normalization hole controls: DRAM and GMI hole control registers define hole validity and offset.

## Control Flow

This chunk has no runtime control flow. Its macros are compile-time constants that are expanded by consumers using token-pasting and bitfield update helpers.

The implied consuming flow is:

1. A driver source includes this `*_sh_mask.h` file together with the matching MMHUB offset header.
2. Register access code selects a register name and field name.
3. Helper macros combine `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to clear, pack, extract, or update the field in a 32-bit MMIO register value.
4. Hardware state changes only when external code writes the resulting value to MMIO.

Because these constants describe hardware bit layouts, an incorrect shift or mask can redirect a field update to a different field without causing a compiler error. The chunk therefore affects control flow indirectly through hardware configuration results: bandwidth scheduling, virtual channel routing, credit accounting, error reporting, address normalization, and memory fabric routing can change if consumers use wrong values.

## State And Data Effects

The chunk itself has no mutable state. It defines symbolic compile-time data for hardware register fields.

External state affected by consumers includes:

- DAGB5 read/write scheduling: max burst, lazy timers, virtual channel routing, bandwidth windows, OSD limits, urgency levels, and GMI/DAGB jump controls.
- DAGB5 credit and pending state: credit counters/limits and busy masks for TLB, OARB, OSD, global-send, data bus, and related request paths.
- Clock and low-power behavior: clock-gating timing and override bits for write, L1 TLB write, and ATCVM write blocks.
- Diagnostics and fault state: fatal error filtering/clear/status fields, FIFO/credit-full status bits, and performance counter select/mode/trigger/control fields.
- MMEA0 request arbitration and routing: CID-to-group, group-to-VC, lazy accumulation, CAM depth/reorder, priority coefficients, urgency masking, and quantitative thresholds.
- MMEA0 address decoding/normalization: range validity, interleave configuration, fabric destination, base/limit/offset selection, mega-range setup, and DRAM/GMI hole offsets.

The regular field shapes are state invariants in their own right. For example, client maps pack 16 2-bit CIDs into one 32-bit register, max-burst/lazy client tables commonly pack eight 4-bit clients into one register, and urgency masks map CIDs 0-31 to one bit each.

## Dependencies

- The paired offset header for the same IP version supplies register addresses; this file supplies only bit positions and masks.
- AMDGPU/MMHUB C code and generated register tables depend on the exact macro names and the `REGISTER__FIELD__SHIFT` / `REGISTER__FIELD_MASK` spelling convention.
- Bitfield helper macros elsewhere in the driver are expected to combine these values for pack/extract/update operations. This chunk does not define those helpers.
- Hardware semantics are external to this header. Names identify likely behavior, but valid value ranges, reset values, programming order, and side effects must be taken from the ASIC register specification or consuming driver code.
- Adjacent chunks define omitted portions of the same generated header and are required for whole-file validation of balanced shift/mask pairs.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. Hand edits to numeric constants are high risk because a syntactically valid mask/shift can still program the wrong hardware field.
- Shift/mask pairs must match field widths. Many patterns are mechanically regular, such as 4-bit fields at shifts `0x0, 0x4, ... 0x1c`, 2-bit CID group fields, 3-bit group/priority fields, and 32-bit busy or mask bitmaps.
- Token-pasting consumers require exact macro spelling. Renaming a register prefix, field token, or suffix can break compilation even when the value remains correct.
- Repeated register shapes are intentional. `DAGB5_WRCLI0` through `DAGB5_WRCLI15`, `DAGB5_RD_VC0_CNTL` through `DAGB5_RD_VC7_CNTL`, and many DRAM/GMI read/write priority registers share field layouts by design.
- Some full-register masks such as busy, reserve, and performance-counter low fields use `0xFFFFFFFFL`; static checks should not flag them as overbroad without register context.
- The range begins and ends mid-structure. Local validation would see an apparent extra mask at the beginning and an incomplete comment-only register at the end; those are chunking artifacts, not necessarily source defects.
- Address normalization fields are especially sensitive because base, limit, interleave, hole, and destination-fabric values can affect memory routing. A wrong mask here may compile cleanly while causing broad memory access failures.

## Unresolved Cross-Chunk References

- Lines before 9440 contain the start of `DAGB5_RD_ADDR_DAGB_LAZY_TIMER0`, including the missing `CLIENT0__SHIFT` and its register comment.
- Lines after 11794 contain the fields for `MMEA0_ADDRNORMDRAM_NP2_CHANNEL_CFG` and subsequent address-decoder registers; line 11794 alone does not define that register's API.
- The matching MMHUB 1.7 offset header is needed to map these field definitions to MMIO addresses.
- Consuming AMDGPU code is needed to determine which fields are actively programmed, read-only status, write-one-to-clear, reserved, or debug-only.
- Reset values, legal programming sequences, and hardware-specific constraints are not visible in this generated mask header chunk.

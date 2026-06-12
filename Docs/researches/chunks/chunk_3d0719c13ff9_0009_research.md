# Chunk Research: chunk_3d0719c13ff9_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 20266-22742

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice for AMD display HUBP-related blocks. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include guards are defined in this range.

The chunk starts in the middle of `HUBP1_DCHUBP_MALL_SUB_VP`, continues through the remaining HUBP1 debug/MALL status fields, then covers full field definitions for the `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON7` address blocks. It then covers full `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8` blocks, followed by the start of `HUBP3` and the beginning of `HUBPREQ3`. The chunk ends at the `//HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` comment before that register's field macros.

There are 2,122 visible `#define` lines. The main macro prefixes in this chunk are `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, `DC_PERFMON7`, `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, `DC_PERFMON8`, `HUBP3`, and the first `HUBPREQ3` address-field macros.

## APIs And Data Defined

The public API surface is the set of generated `#define` constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants define bit positions and masks for register fields. They are consumed through token-pasting register access macros such as `HUBP_SF(...)`, `REG_UPDATE(...)`, `REG_GET(...)`, and table initializers in the DCN display code.

Major visible API groups:

- `HUBP1` tail fields: completes `DCHUBP_MALL_SUB_VP`, then defines debug DB/debug mux/perf measurement/MALL status fields. MALL status exposes request, response, in-use, prefetch, retrieve, cursor-local, CRQ/MRQ/DRQ busy/outstanding, and SubVP state bits.
- `HUBPREQ1` and `HUBPREQ2`: define surface pitch, VMID, primary/secondary luma and chroma surface addresses, primary/secondary meta addresses, DCC/TMZ surface control, flip control, flip interrupt state, in-use and earliest-in-use addresses, expansion mode, TTU/QoS controls, VM aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor fetch settings, memory power control/status, UCLK pstate force, and request status registers.
- `HUBPRET1` and `HUBPRET2`: define return-path/control fields for DET buffer base, crossbar source selection, pack disable, memory power control/status, read-line controls, read-line values/status, and interrupt masks/status/clear bits.
- `CURSOR0_1` and `CURSOR0_2`: define cursor enable/mode/request mode/magnify/pitch/lines-per-chunk fields, cursor base address/size/position/hot spot/stereo/destination offset, cursor memory power state, DMDATA address/control/QoS/status/software data fields, and HUBP 3DLUT control/address/DLG parameter fields.
- `DC_PERFMON7` and `DC_PERFMON8`: define perf counter control, counter clear/send, counter event selection, counter state, perfmon enable/mode/state, sample delay, sticky status, test debug index/data, event-control selection, counter value high/low fields, and high/low output registers.
- `HUBP2` and `HUBP3`: define surface config/address/tiling/viewport fields, request-size configuration, HUBP control including underflow status/clear, clock control/gating status, VMPG config, MALL config/SubVP, debug muxes, measurement windows, and MALL status.
- `HUBPREQ3` beginning: defines pitch, VMID, primary/secondary surface address low/high and chroma variants through `HUBPREQ3_DCSURF_SECONDARY_SURFACE_ADDRESS_HIGH_C`.

## Control Flow

There is no direct runtime control flow. The chunk affects control flow indirectly by supplying compile-time field metadata used by hardware register access helpers.

Typical consuming flow:

1. DCN 4.2 code includes `dcn_4_2_0_offset.h` and this matching `dcn_4_2_0_sh_mask.h`.
2. Resource initialization in `dcn42_resource.c` expands register-list and mask/shift-list macros, including `HUBP_REG_LIST_DCN42_RI(id)` and `HUBP_MASK_SH_LIST_DCN42(...)`.
3. Token-pasting macros combine instance-specific register names, offsets from the offset header, and these mask/shift constants into register tables such as `hubp_regs`, `hubp_shift`, and `hubp_mask`.
4. HUBP implementation code then calls register helpers to program or read fields for surfaces, flips, VM, cursor, MALL/SubVP, return-path, and perf counters.

If a shift or mask is wrong, later `REG_UPDATE`, `REG_SET`, or `REG_GET` operations can write or read the wrong bits while still targeting the intended register address.

## State And Data Effects

The chunk has no mutable state and performs no hardware access by itself. Its constants describe hardware state layouts for consumers.

Consumer-visible state covered by this range includes:

- Surface fetch state: tiling, viewport, pitch, luma/chroma addresses, meta addresses, DCC enable/independent-block controls, and TMZ bits.
- Flip/update state: update lock, flip type, stereo sync, pending status, pending delay/min time, GSL enable/mask, triple-buffer enable, flip interrupt masks/types/clear/status.
- VM and memory request state: VMID, system aperture, L1 TLB controls, DMDATA VM controls, request sizing, TTU/QoS, prefetch, blank/vblank/nominal timing, destination dimensions, and UCLK pstate force.
- Power and clock state: HUBPREQ/HUBPRET/CURSOR memory power controls and status, HUBP clock enable/gate disable/clock-on status, VMPG and MALL configuration.
- Cursor and DMDATA state: cursor format/control/address/position, cursor request mode, stereo fields, DMDATA address/control/QoS/status/software path, and cursor 3DLUT DMA fields.
- Diagnostic state: HUBPREQ debug, HUBP debug muxes, measurement windows, MALL status bits, HUBPREQ status registers, HUBPRET interrupts/read-line status, and DC perf monitor counter state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c` includes this header and initializes `hubp_shift`/`hubp_mask` with `HUBP_MASK_SH_LIST_DCN42(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN42(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn42/dcn42_hubp.h` extends the HUBP mask/shift list for DCN 4.2, including cursor/HUBP 3DLUT fields whose instance variants appear in this chunk for `CURSOR0_1` and `CURSOR0_2`.
- The register offset partner is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`; this chunk only defines field positions and masks, not MMIO offsets.
- Shared HUBP register-list and consumer code comes through older DCN layers such as `dcn32_resource.h`, `dcn35_hubp.h`, `dcn31_hubp.h`, `dcn20_hubp.c`, `dcn21_hubp.c`, `dcn32_hubp.c`, and `dcn35_hubp.c`.
- Other DCN 4.2 users include DMUB, IRQ, GPIO, clock-manager, and resource files that include this generated header, though this chunk's visible fields are most directly tied to HUBP/HUBPREQ/HUBPRET/cursor/perfmon programming.

## Risks And Invariants

- Exact generated values are the core invariant. A single wrong `__SHIFT` or `_MASK` silently corrupts bitfield programming.
- Mask and shift pairs must remain synchronized. For example, address-high masks are 16-bit fields while address-low masks are 32-bit fields; treating them uniformly would corrupt address programming.
- Instance suffixes are semantically significant. `HUBPREQ1_*`, `HUBPREQ2_*`, and `HUBPREQ3_*` usually have the same field layout, but token-pasting consumers require the correct instance number to bind to the matching register table entry.
- This chunk begins and ends on register-block boundaries only partially. Local validation must not report `HUBP1_DCHUBP_MALL_SUB_VP` or `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` as malformed solely because their adjacent definitions are outside the requested line range.
- Repeated block shapes are intentional. `HUBPREQ1` and `HUBPREQ2`, `HUBPRET1` and `HUBPRET2`, `CURSOR0_1` and `CURSOR0_2`, `DC_PERFMON7` and `DC_PERFMON8`, and `HUBP2` and `HUBP3` repeat field layouts for different hardware instances.
- Several fields are status or clear bits, not ordinary writable configuration fields. Misusing masks such as underflow clear, flip clear, interrupt clear, memory power status, or perf counter clear can change hardware state rather than just observe it.
- Security-sensitive and compression-sensitive fields are present: TMZ surface/meta bits and DCC enable/independent-block fields must match surface allocation metadata and driver policy.
- Clock/power-gating fields influence hardware availability. Incorrect HUBP clock gate or memory power programming can make later register operations unreliable even if the bitfield access compiles.

## Unresolved Cross-Chunk References

- Lines before 20266 contain the start of `HUBP1_DCHUBP_MALL_SUB_VP` and earlier `HUBP1` surface/config/control fields, including the missing comment and preceding shift definitions for that register.
- Lines after 22742 contain the `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` field macros, the rest of `HUBPREQ3`, likely matching `HUBPRET3`, `CURSOR0_3`, perfmon, later instances, and the closing parts of this generated header.
- The matching offset header is required to resolve which MMIO address each field belongs to; this chunk alone only provides bit layout.
- Runtime semantics of enumerated field values, such as flip type, cursor mode, MALL selection, perf event selectors, TTU modes, VM modes, and power-gating controls, are not defined here.
- The generator or register database that produced these masks is outside the chunk, so hardware-authoritative reasons for field widths, reserved gaps, and instance numbering cannot be verified locally.

# Chunk Research: chunk_5d880b679bdc_0033

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 78303-80629

## Scope

This chunk is a generated AMD NBIO 7.0 register shift/mask header slice. It defines preprocessor constants only; there are no C functions, structs, enums, static data objects, or executable statements. The constants expose bit positions (`__SHIFT`) and bit masks (`_MASK`) for hardware registers in the NBIO RAS and PSP RAS configuration areas, plus the tail of an earlier IOHC SION client4 credit section.

The chunk contains 2180 `#define` macros. It begins with `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Upper` and related client4 credit allocation registers before the visible `nbio_iohub_nb_rascfg_ras_cfgdec` address block starts at line 78335. It ends inside `PSP_EGRESS_POISON_STATUS_HI`; bits 0-27 shifts are present in this chunk, while the remaining shifts and all masks for that register continue after line 80629.

## APIs and Register Surfaces

The exported API is the macro naming contract used by register access code:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the mask as a long integer literal, usually `0x...L`.
- Full-width 32-bit fields use shift `0x0` and mask `0xFFFFFFFFL`.
- Single-bit status fields use one shift and one one-hot mask.
- Repeated per-bit status registers enumerate bits as `_0` through `_31` or `Id0` through `Id31`.

Visible register groups:

- IOHC SION client4 tail: `IOHC_SION_S1_Client4_WrRsp_TimeSlot_Upper`, request/data/read-response/write-response pool credit allocation lower/upper registers, and `IOHC_SION_LiveLock_WatchDog_Threshold`. These are all single-field register macros except the watchdog threshold, whose visible mask is `0x000000FFL`.
- `nbio_iohub_nb_rascfg_ras_cfgdec`: the main NBIO RAS configuration/status block. It includes parity controls, parity severity controls, global RAS status, parity error status/counters, miscellaneous RAS controls, scratch registers, event action controls for parity and PCIe/NBIF ports, sync flood/NMI status, poison controls/status/masks/severity, and APML controls/status/trigger fields.
- `nbio_iohub_nb_psprascfg_pspras_cfgdec`: the start of the PSP RAS configuration/status block. This chunk includes `PSP_SYNCFLOOD_STATUS`, `PSP_INTERNAL_POISON_STATUS`, `PSP_EGRESS_POISON_STATUS_LO`, and the beginning of `PSP_EGRESS_POISON_STATUS_HI`.

Important field layouts:

- `PARITY_CONTROL_0` splits two 16-bit thresholds: corrected parity at bits 15:0 and uncorrectable poison/UCP threshold at bits 31:16.
- `PARITY_CONTROL_1` configures parity error injection: group select, group type select, ID select, command, trigger, and inject-allow fields.
- `PARITY_SEVERITY_CONTROL_{UNCORR,CORR,UCP}_0` encodes severity for groups 0-4 as adjacent 2-bit fields.
- `RAS_GLOBAL_STATUS_LO` reports global parity/event sources such as corrected/nonfatal/fatal/SERR parity, hotplug wake/NMI/SCI/SMI, software SMI/SCI/NMI, APML NMI, APML sync flood, pin sync-flood NMI, and private APML sync flood.
- `RAS_GLOBAL_STATUS_HI` maps aggregate per-port errors for `PCIE0PortA` through `PCIE0PortG` and `NBIF1PortA/B`.
- `PARITY_ERROR_STATUS_{UNCORR,CORR,UCP}_GRP0` through `_GRP4` expose 32 individual detected-ID bits per group.
- `PARITY_COUNTER_{CORR,UCP}_GRP0` through `_GRP4` expose count and overflow fields for each group.
- Repeated `*_ACTION_CONTROL` registers use the same four-field action schema: `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`. The targets include generic parity classes, PCIe0 ports A-G, and NBIF1 ports A-B, with SERR/internal fatal/internal nonfatal/internal corrected/external fatal/external nonfatal/external corrected/parity variants.
- `SYNCFLOOD_STATUS` and `PSP_SYNCFLOOD_STATUS` identify sync flood sources from RAS control, APML, pin, private source, and IOHC ports 8-31.
- `POISON_ACTION_CONTROL` defines action controls for internal poison, egress poison low segment, and egress poison high segment.
- `INTERNAL_POISON_STATUS` and `PSP_INTERNAL_POISON_STATUS` expose bits 0-7. `INTERNAL_POISON_MASK` masks those 8 bits.
- `EGRESS_POISON_STATUS_LO/HI` and `PSP_EGRESS_POISON_STATUS_LO/HI` expose per-bit poison status fields; the normal NBIO pair is complete here, but the PSP high register is split by the chunk boundary.
- `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER` cover APML error reporting, NMI/sync-flood enable, output disable, and NMI trigger.

## Control Flow

There is no runtime control flow in this chunk. Compile-time consumers include this header and compose register reads/writes using the shift and mask constants. Any actual sequencing, locking, polling, write-one-to-clear behavior, or error-handling policy lives in driver code or hardware documentation outside this chunk.

The logical hardware flow implied by the macro families is:

1. Configure thresholds, severity, masks, and action controls.
2. Hardware records parity, poison, sync-flood, APML, NMI, PCIe, and NBIF status bits.
3. Driver code can decode status registers by applying the masks and shifts.
4. Action-control fields determine whether an error can generate APML reporting, interrupts, link disable, or sync flood.

## State

The state represented here is hardware register state, not in-memory software state. State categories include:

- Configuration: parity thresholds, parity error injection controls, severity controls, miscellaneous RAS output/interrupt enables, poison masks, poison severity maps, APML enables, and action controls.
- Status: global RAS low/high status, parity error detected bits, sync flood sources, NMI source, poison status bits, APML status bits, and PSP-specific poison/sync-flood status.
- Counters: corrected and UCP parity counters with overflow bits for groups 0-4.
- Scratch: `RAS_SCRATCH_0` and `RAS_SCRATCH_1` are full-width 32-bit scratch fields.

Because this is a raw generated mask header, it does not define access width, volatility, reset values, read side effects, or clear semantics.

## Dependencies

This chunk depends on surrounding generated register headers for the corresponding register offsets and address-space selection. The sibling `_sh_mask.h` file supplies only field layout constants; actual register addresses are normally found in matching offset headers in the same AMD ASIC register include area.

The visible address-block comments establish two hardware namespaces:

- `nbio_iohub_nb_rascfg_ras_cfgdec`
- `nbio_iohub_nb_psprascfg_pspras_cfgdec`

The initial IOHC SION client4 macros are part of an address block that starts before this chunk, so their containing block is not visible here.

Representative searches for selected macros in the AMD DRM tree showed these names primarily as generated header definitions and sibling ASIC-version variants, not as direct C call sites in this inspected output. Consumers may use token-pasting access helpers, generated tables, or version-specific aliases that are not obvious from plain literal macro-name search.

## Risks

- Boundary risk: `PSP_EGRESS_POISON_STATUS_HI` is incomplete in this chunk. Any per-chunk parser or report merger must combine this with the next chunk to see bits 28-31 and the masks for bits 0-31.
- Boundary risk: the first IOHC SION client4 macros lack their address-block comment in this slice, so attributing them requires the previous chunk.
- Generated-header risk: hand edits to these constants would be high risk because mismatched shifts/masks would silently corrupt hardware register programming.
- Width/sign risk: masks use long integer suffixes such as `0x80000000L`. Consumer code should use unsigned-width-safe operations when shifting or comparing high bits.
- Semantic risk: masks identify bit positions but not behavior. Status bits may be sticky, write-one-to-clear, read-clear, or level-sensitive depending on hardware semantics outside this header.
- Repetition risk: many register families differ only by port, severity class, or group number. Copy/paste or automated transformation errors are easy to miss unless validated against source register specifications.
- Hardware-action risk: fields controlling sync flood, interrupt generation, APML error output, and link disable affect platform error handling. Incorrect programming can suppress fatal reporting or trigger disruptive actions.

## Unresolved Cross-Chunk References

- The IOHC SION address block and preceding client4 schedule/burst/time-slot registers start before line 78303.
- `PSP_EGRESS_POISON_STATUS_HI` continues after line 80629 with remaining shift definitions and masks.
- PSP parity controls begin after this range; line 80667 in nearby context starts `PSP_PARITY_CONTROL_0`, but it is outside this chunk.
- Register offset definitions, reset values, access permissions, and field meanings beyond names are outside this `_sh_mask.h` slice.
- Runtime use sites for these macros require cross-referencing NBIO 7.0 driver code, generated offset headers, and any macro-token-pasting register access helpers.

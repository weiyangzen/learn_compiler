# Chunk Research: chunk_1edac8b4fe61_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 34202-36648

## Scope

This chunk is a generated-style AMD NBIO 7.0 register field header section. It contains only C preprocessor constants for register field shifts and masks; it defines no functions, structs, enums, inline helpers, or executable statements. The constants are intended to be paired with register address definitions elsewhere and used by driver code or register helper macros to compose, extract, and test MMIO/SMN register fields.

The slice starts in the middle of `BIF_BX_PF0_INTERRUPT_CNTL`: the field shifts and masks immediately before line 34202 are outside this chunk, while this chunk includes the tail of that register's masks and then continues through multiple NBIF/BIF/RCC register blocks. The slice ends in the middle of `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE`: it includes only the two shift definitions for `PME_RESTORE_PME_EN` and `PME_RESTORE_PME_STATUS`; the matching masks are in the next chunk.

## APIs and Constants

The exposed API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families in this chunk:

- `BIF_BX_PF0_*`: PF0 BIF controls for interrupts, CLKREQB pad behavior, feature gating, doorbells, framebuffer access, transaction-pending state, BACO power control and exit timers, VDDGFX compare/stall windows, HDP coherency flush requests/done bits, mailbox transport/receive words, mailbox interrupts, VMHV mailbox status/control, and GPUIOV config sizes.
- `SHADOW_*`, `SUC_*`, and `SUM_*`: shadow configuration-space style bridge fields and index/data register pairs.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, `RCC_DWNP_DEV0_1_*`, `RCC_EP_DEV1_*`, `RCC_DWN_DEV1_*`, and `RCC_DWNP_DEV1_*`: RCC endpoint/downstream PCIe port fields for scratch registers, control, interrupt control/status, config/bus controls, requester ID, LTR, DPA capability/control/allocation, error control, RX/TX behavior, and link-speed controls.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP0`: strap bits for device/function enablement and BAR-related policy visible for RCC device 0 EPF0.
- `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, `OUTSTANDING_VC_ALLOC`: miscellaneous BIF block controls for scratch state, interrupt line behavior, and VC allocation accounting.
- `BIFC_*`: BIF controller controls and status, including misc controls, BME error logs, DMA attribute overrides for device/function pairs, throttle/host arbitration/GSI controls, PCIe function controls, SDP controls, performance counter selectors/counts, and error/protocol-gating controls.
- `NBIF_*`, `SMN_MST_*`: NBIF virtual-wire controls, SMN virtual-wire change disable/reset/trigger registers, MGCG/deep-sleep LCLK controls, SMN master endpoint control groups, and power-gating controls.
- `BIF_SELFRING_*` and `BIF_GMI_*`: self-ring vector/buffer controls and GMI WRR/completion-buffer reservation fields.
- `RCC_PFC_AMDGFX_*`, `RCC_PFC_AMDGFXAZ_*`, `RCC_PFC_PSP_*`, and start of `RCC_PFC_USB3_0_*`: PFC blocks exposing LTR latency/requirement fields, PME restore fields, sticky PCIe error restore status/TLP header captures, TLP prefix capture, and auxiliary power override fields.

Notable repeated field patterns:

- HDP flush registers expose per-client bits for `CP0` through `CP9`, `SDMA0`, and `SDMA1` in both request and done registers.
- VDDGFX lower registers expose a 16-byte-aligned-looking lower-address field starting at bit 2 plus compare-enable and stall-enable bits at bits 30 and 31; upper registers contain the matching upper-address field.
- PFC LTR controls use the same snoop/non-snoop latency value, latency scale, and requirement layout across AMDGFX, AMDGFXAZ, PSP, and USB3_0 instances.
- PFC sticky restore groups store individual PCIe error status bits in `_STICKY_RESTORE_0` and raw captured TLP header/prefix dwords in `_STICKY_RESTORE_1` through `_5`.

## Control Flow

There is no runtime control flow in this chunk. Any behavioral sequencing is implied by register semantics only:

- Doorbell monitor/status/clear fields imply an external flow where hardware sets status bits, software reads them, and software writes clear bits.
- HDP coherency flush request/done fields imply software or firmware requests flushes per client and then polls or observes matching done bits.
- BACO control and exit timer fields imply a power-state transition sequence coordinated with BIF LCLK switching, dummy cycles, sideband timers, hardware auto-flush, RSMU interrupt clearing, and auto-exit policy.
- Transaction-pending and BME status fields imply polling or checking before reset, FLR, power transition, or error handling.
- PFC PME restore and sticky restore fields imply restore-after-power-management handling for PCIe PME and error status/header capture.

Those flows are not implemented here; they must be validated against driver code using these macros and the corresponding register address definitions.

## State and Data Model

The data modeled by this chunk is hardware register state:

- Single-bit enable/status/clear fields, such as doorbell interrupt status/clear, framebuffer read/write enable, BACO enable/power-off/auto-exit, VDDGFX compare/stall enable, HDP flush request/done bits, interrupt-line polarity/enable, and PME restore bits.
- Packed counters/timers, such as interrupt delay counters, BIF busy delay, BACO exit timers, LTR latency values/scales, BME dummy counts, performance counters, and virtual-wire change controls.
- Address/window fields, such as VDDGFX lower/upper compare windows, doorbell global aperture bases, ring buffer base/write-pointer addresses, requester IDs, shadow base/limit fields, and self-ring aperture controls.
- Diagnostic captures and error/status state, including atomic error logs, BME error logs, PCIe error controls/status, TLP header/prefix restore dwords, and NBIF register-interface error controls.
- Per-function or per-device duplicated policy fields, especially DMA attribute override registers for device 0 and device 1 function pairs.

The macros do not encode volatility, access type, reset values, write-one-to-clear behavior, or read/modify/write ordering requirements. Those properties must come from the register specification or driver usage sites.

## Dependencies

This chunk depends on the larger ASIC register header ecosystem:

- Register address macros are not defined here. Consumers need matching address/header definitions, likely in companion NBIO 7.0 offset/header files or earlier/later sections of this same generated register set.
- Field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or driver-specific MMIO/SMN accessors are expected consumers of the `__SHIFT` and `_MASK` convention, but they are not present in this chunk.
- The `addressBlock:` comments name hardware decode blocks such as `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, `nbio_nbif0_rcc_shadow_reg_shadowdec`, `nbio_nbif0_rcc_ep_dev*_RCCPORTDEC`, `nbio_nbif0_bif_misc_bif_misc_regblk`, and `nbio_nbif0_rcc_pfc_*_RCCPFCDEC`; actual base addresses and decode routing are outside this line range.
- PF0-specific `BIF_BX_PF0_*` definitions have parallel PF1 or unprefixed versions elsewhere in the file. Cross-function code must select the correct namespace rather than assuming these PF0 masks apply globally.

## Risks

- Boundary truncation risk: the chunk begins inside `BIF_BX_PF0_INTERRUPT_CNTL` and ends inside `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE`, so merged documentation must reconcile neighboring chunks for complete register entries.
- Generated-header duplication risk: many register layouts are repeated across device/function/PFC instances with near-identical fields. Manual edits or manual documentation can easily copy the wrong prefix while preserving plausible masks.
- Mask/shift correctness is critical: a one-bit error in these constants would change hardware programming behavior, especially for reset, FLR pending checks, BACO power control, doorbell translation, HDP flushing, DMA attributes, and PCIe error handling.
- Access-semantics ambiguity: status and clear fields are listed as masks only; this chunk does not indicate whether fields are read-only, write-one-to-clear, sticky, destructive-on-read, or reserved-on-write.
- Reserved and spare fields appear throughout (`RSV`, `SPARE`, `RESERVED`). Consumers must avoid inferring safe write values from masks alone.
- Power-management fields cross subsystem boundaries: BACO, VDDGFX, LCLK MGCG/deep sleep, LTR, PME, and AUX power override fields may interact with SMU/RSMU/PSP firmware flows not represented in this header.
- Error logging and restore fields expose raw diagnostic state. Consumers need external interpretation for PCIe error classes, TLP header dwords, and prefix values.

## Unresolved Cross-Chunk References

- Lines before 34202 contain the start of `BIF_BX_PF0_INTERRUPT_CNTL`, including its comment and earlier shift definitions. This chunk only includes the tail of that register group plus `BIF_BX_PF0_INTERRUPT_CNTL2`.
- Lines after 36648 contain the masks for `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE` and likely the remaining USB3_0 PFC sticky restore/auxiliary power entries.
- Register address definitions and base addresses for every register named in this chunk are outside this slice.
- Driver call sites that program or read these masks are outside this header chunk; control-flow conclusions here are therefore inferred from field names only.
- Access-type metadata, reset values, hardware errata, and firmware ownership rules are not visible in this chunk.

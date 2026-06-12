# Chunk Research: chunk_fdd5a32b3ebf_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 36878-39278

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 shift/mask header. It contains C preprocessor constants for register bitfield positions and bit masks, not executable C code. The range starts at the tail of `RCC_STRAP1_RCC_BIF_STRAP1` mask definitions, covers a large set of `RCC_STRAP1`, `RCC_EP_DEV0_1`, `RCC_DWN_DEV0_1`, `RCC_DWNP_DEV0_1`, `RCC_DEV0_1`, `BIF_BX1`, and `BIF_BX_PF1` bitfields, and ends mid-definition of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2`.

The visible address blocks are:

- Existing `nbio_nbif0_rcc_strap_rcc_strap_internal` content for `RCC_STRAP1_*`, continuing from the previous chunk.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1` for endpoint-side PCIe control, interrupt, DPA, PME, TX/RX, error, and link-speed fields.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` for downstream-port PCIe fields.
- `nbio_nbif0_rcc_dev0_BIFDEC1` for RCC device-level error, BACO, reset, GPU IOV, bus, configuration aperture, XDMA, bus number, peer aperture, link, requester ID, LTR, and arbitration fields.
- `nbio_nbif0_bif_bx_BIFDEC1` for BIF/BX global fields including resets, interrupts, doorbells, BACO timers, address LUT entries, VF enable/status bitmaps, ring buffer registers, mailbox index, GPUIOV sizes, and pad controls.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` for PF1 BME/atomic error logging, doorbell GPA aperture, HDP coherency flush/invalidate controls, GPU HDP request/done bitmaps, PF mailbox buffers/control/interrupts, and VMHV mailbox fields.
- A new `nbio_nbif0_rcc_strap_rcc_strap_internal` section for `RCC_STRAP2_*` begins near the end of the range.

## APIs And Data Defined

- The public API surface is 2,151 `#define` constants. They are named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Within this range there are 1,080 visible shift constants and 1,071 visible mask constants. The imbalance is caused by chunk boundaries: the chunk starts with mask-only tail lines from `RCC_STRAP1_RCC_BIF_STRAP1` and ends before all masks for `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` appear.
- Shift values encode the least-significant bit of each field. Mask values encode the field width and position, usually as 32-bit hex literals with `L` suffixes.
- The constants are compile-time register-field metadata used by AMDGPU/NBIO register access helpers and token-pasting macros. They do not define functions, structs, enums, storage, or inline helpers.

Major visible register-field families include:

- `RCC_STRAP1_RCC_BIF_STRAP2` through `RCC_STRAP1_RCC_BIF_STRAP6`: PCIe switch/upstream strap behavior, indirect access disable bits, link-down DMA-drop policy, ASPM/LTR and power-break timing, VLINK timers, software aperture control, emergency power reduction, and Gen5/32GT enable straps.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP*`: device 0 port capability straps for ARI/ACS/AER, device/subsystem IDs, payload and link-width support, modified TS and alternate protocol capabilities, ECRC/ECN/extended tags, latency fields, link bandwidth notifications, LTR/OBFF/PM/atomic support, equalization presets, slot power limits, interrupt/message configuration, reset timing, bus/device/function numbering, MSI/MSI-X/PASID/PRI/ACS capabilities, DLF, VC, and other PCIe capability fields.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`: endpoint function strap fields for PF/VF-related capability exposure, BAR sizing/prefetchability, FLR, IDO, ATS/PASID/PRI, SR-IOV, MSI/MSI-X, requester IDs, link and latency behavior, and miscellaneous endpoint configuration.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, and `RCC_DWNP_DEV0_1_*`: active PCIe endpoint/downstream control and status fields such as config-space access controls, BAR/page sizes, PME, DPA substates, LTR message fields, interrupt masks/status, ECRC, link-speed control, RX/TX control, error masks, and poison/error handling.
- `RCC_DEV0_1_*`: device-level NBIO/RCC fields for resets, BACO control, VM/GPUIOV address regions, console IOV offsets/strides, peer register and framebuffer apertures, config aperture sizing, XDMA addresses, feature gates, bus-number capture/list controls, dev/function lists, link control, LTR switch control, and memory-hub arbitration.
- `BIF_BX1_*`: bridge/interconnect fields for bus control, resets, interrupt routing, CLKREQ and pad controls, feature gating, doorbell routing/interrupt controls, VF MMIO/doorbell/framebuffer enable and status bitmaps, BACO timers, LUT controls and entries, remap flush controls, ring buffer base/pointers, mailbox index, GPUIOV config sizes, and PCIe pad control.
- `BIF_BX_PF1_*`: per-PF fields for BME/atomic error status and clear bits, self-ring doorbell GPA aperture, HDP coherency flush/invalidate control, engine-indexed GPU HDP flush/invalidate request and done bitmaps, transaction-pending status, LUT bypass, mailbox transmit/receive dwords, mailbox handshakes, mailbox interrupt enables, and compact VMHV mailbox data/valid/ack fields.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP0` through the beginning of `RCC_STRAP2_RCC_DEV0_PORT_STRAP2`: a second strap set begins with device 0 port identity/capability fields that mirror earlier `RCC_STRAP1` port straps.

## Control Flow

There is no runtime control flow in this chunk. The content is preprocessor data.

The typical consuming flow is indirect:

1. Driver code includes generated NBIO offset and shift/mask headers for the target ASIC generation.
2. Register accessor macros paste a register and field name into `*_MASK` and `*__SHIFT` symbols.
3. Helper code reads a 32-bit MMIO register value, applies the mask and shift to extract a field, or constructs an update value by shifting and masking.
4. The resulting register access affects PCIe/NBIO behavior such as strap-derived capability exposure, link controls, error handling, doorbells, HDP flush/invalidate requests, VF aperture enablement, and mailbox handshakes.

Because the macros are used by token-pasting register helpers, the exact names are part of the API. A field name typo can be as harmful as an incorrect numeric mask because consumers may fail to compile or silently use the wrong field if a similarly named macro exists.

## State And Data Effects

- The chunk itself owns no mutable state and performs no I/O.
- Its constants describe mutable hardware state exposed through NBIO/RCC/BIF registers.
- Strap fields describe configuration state that is usually latched from fuses, ROM straps, or hardware strap sources and then reflected to driver-visible registers.
- Endpoint/downstream control fields describe state for PCIe capabilities, link management, error masking, ECRC behavior, PME/DPA behavior, request IDs, and link-speed control.
- Device-level `RCC_DEV0_1_*` fields describe state for reset/BACO, GPU IOV, peer apertures, bus numbering, config aperture sizing, XDMA address windows, LTR, and arbitration.
- `BIF_BX1_VF_*` enable/status bitmaps expose per-VF state across up to 31 visible VF bits for register writes, doorbells, and framebuffer access.
- `BIF_BX_PF1_GPU_HDP_*` request/done fields expose per-engine flush/invalidate state for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engine bits up to bit 31.
- Mailbox fields describe handshaking state through data dwords, valid bits, ack bits, interrupt enables, and VMHV transmit/receive nibbles.

## Dependencies

- This header depends on the matching NBIO 7.7.0 offset header for register addresses. The constants here only describe fields within registers, not the register locations.
- Consumers depend on AMDGPU register helper macros that combine offset constants with these `*_MASK` and `*__SHIFT` constants for field extraction and update.
- The field naming convention depends on generated ASIC register databases. Register families and field names should be treated as hardware ABI, not hand-designed local names.
- The RCC strap constants depend on the surrounding strap groups outside this chunk for complete device strap coverage. `RCC_STRAP1_RCC_BIF_STRAP1` begins before the chunk, and `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` continues after it.
- Runtime meaning also depends on PCIe/NBIO hardware semantics documented outside this source file. For example, whether a field is read-only status, write-one-to-clear, strap-only, or normal R/W cannot be proven from masks alone.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit error in a mask or shift can redirect a field update to an adjacent PCIe/NBIO control bit.
- Every complete field should have a coherent pair: `__SHIFT` gives the low bit and `_MASK` should cover the same bit range. Chunk-local validation must allow incomplete pairs at the requested range boundaries.
- Repeated register shapes are intentional. Examples include VF enable/status bitmaps, HDP request/done bitmaps, DPA substate allocation registers, peer aperture high/low pairs, and LUT entries. Duplicate widths or values inside these families are not automatically suspicious.
- Several fields look like status/clear pairs, such as BME and atomic error log fields with `CLEAR_*` masks. Incorrect writes to these fields may clear hardware diagnostics or fail to clear sticky error state.
- Doorbell, VF, GPUIOV, and mailbox fields affect virtualization and host/GPU communication paths. Mask mistakes in these areas can expose or block guest access, route interrupts incorrectly, or break PF/VF coordination.
- Strap fields advertise PCIe capabilities such as ACS, AER, ATS, PASID, PRI, MSI-X, SR-IOV, link width, payload size, and power management. Incorrect definitions can make the driver interpret unsupported capabilities as present or hide supported ones.
- The generated suffix convention is inconsistent by design: shifts use `__FIELD__SHIFT`, masks use `__FIELD_MASK`. Consumers that synthesize names must preserve that convention exactly.

## Unresolved Cross-Chunk References

- Lines before 36878 contain the earlier `RCC_STRAP1_RCC_BIF_STRAP1` shift definitions and lower mask definitions. This chunk only sees its final five masks.
- Lines after 39278 contain the remaining masks for `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` and later `RCC_STRAP2` groups. The visible `RCC_STRAP2_RCC_DEV0_PORT_STRAP2` field list is incomplete in this chunk.
- The include guard, top-of-file license, and earlier generated register families are outside this chunk, so full-header syntactic context is not visible here.
- The matching offset definitions for these register names are outside this chunk and must be consulted to resolve MMIO addresses.
- Driver call sites that read, write, or update these masks are outside this chunk. This report infers usage from generated AMDGPU register-header conventions, not from local executable code.
- Hardware access attributes such as read-only, write-one-to-clear, strap-latched, or reserved behavior cannot be verified from this shift/mask slice alone.

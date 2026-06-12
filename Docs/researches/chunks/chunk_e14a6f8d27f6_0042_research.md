# Chunk Research: chunk_e14a6f8d27f6_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 100121-102528

## Scope

This chunk is a generated-style register shift/mask slice for NBIO 7.0 PCIe/NBIO configuration fields. It contains only C preprocessor `#define` constants and section comments; there are no functions, structs, enums, inline helpers, executable statements, or include-guard transitions in this line range.

The visible range starts inside the `BIFPLR6_2_LINK_STATUS2` field definitions, continues through the tail of the `BIFPLR6_2` PCIe capability/register field set, defines a small `NB_PCIEDUMMY1_2` dummy PCI configuration block, and then begins the `BIF_CFG_DEV0_RC2` root-complex configuration field set. The chunk ends in the middle of `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, after the upstream TX preset shift and before the remaining lane 11 fields and masks.

Within the requested range there are 2,161 `#define` lines: 1,079 `__SHIFT` definitions, 1,082 `_MASK` definitions, and 242 visible register/comment groups. By prefix, the chunk contributes 1,192 `BIFPLR6_2_*` definitions, 18 `NB_PCIEDUMMY1_2_*` definitions, and 951 `BIF_CFG_DEV0_RC2_*` definitions.

## APIs And Data Defined

The API surface is the macro namespace exported by this header. Each register field is represented by paired constants:

- `...__FIELD__SHIFT` gives the low bit position for a field.
- `...__FIELD_MASK` gives the already-positioned bit mask for that field.

The `BIFPLR6_2` part covers PCIe capability and extended-capability fields for one PLR/root-port-like function. Visible groups include MSI and MSI mapping, subsystem ID, vendor-specific capability headers, virtual channel capability/control/status, device serial number, Advanced Error Reporting status/mask/severity/control/logging, root error reporting, PCIe secondary capability, link equalization, ACS, multicast, L1 PM substate, DPC, RP PIO status/mask/severity/system-error/exception/logs, and ESM data-rate capability fields.

The `BIFPLR6_2_PCIE_ESM_CAP_1` through `BIFPLR6_2_PCIE_ESM_CAP_7` macros are dense bitmaps of supported Enhanced Speed Mode rates. They enumerate rates from `ESM_8P0G` through `ESM_28P0G`, assigning one bit per rate step across seven capability registers. These are pure capability bits, not logic for negotiating the speed.

The `NB_PCIEDUMMY1_2` block exposes basic PCI config fields for a dummy NB PCIe device: vendor/device ID, command/status, revision/class code, header type/device type, and a write-oriented header type device-type bit.

The `BIF_CFG_DEV0_RC2` block begins a PCIe root-complex config-space field map. Visible groups include standard PCI header fields, bridge bus numbering, IO/memory/prefetchable windows, interrupt and bridge control fields, PM capability/status, PCIe capability, device/link/slot/root capability and control/status fields, MSI/SSID/MSI-map/vendor-specific definitions, VC resource fields, AER fields, secondary PCIe link equalization controls, lane error status, and lane equalization control registers from lane 0 through the beginning of lane 11.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is preprocessor symbol substitution when consumers include `nbio_7_0_sh_mask.h`.

Typical consuming flow is indirect:

1. NBIO or PCIe driver code includes generated NBIO register offset and shift/mask headers.
2. Code reads a 16-bit or 32-bit PCIe/NBIO register value through MMIO, config-space, or generated register-access helpers.
3. The `_MASK` constants isolate fields and the `__SHIFT` constants align extracted values or prepare write values.
4. Register-update helpers combine masks, shifts, and offsets from companion headers to change hardware state.

Because this chunk has no functions, it does not branch, loop, allocate memory, or call into other code. Its effect on control flow is through correctness of hardware field descriptions: if a mask or shift is wrong, later driver decisions about link state, errors, power management, interrupts, routing, or equalization may be based on the wrong bits.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants that describe hardware state layout.

State represented by these macros includes:

- PCIe link training and equalization status/control, including per-lane presets and lane error bits.
- MSI and MSI-map address/control fields.
- PCI bridge/root-complex command, status, bus number, memory window, IO window, interrupt, and bridge-control fields.
- PCIe PM and L1 substate capability/control fields.
- Advanced Error Reporting uncorrectable/correctable status, masks, severities, header logs, prefix logs, root error command/status, and error source IDs.
- ACS, multicast, DPC, RP PIO, and ESM capability/control/status fields.
- Virtual channel capability/control/resource mapping and negotiation status.

The constants model hardware and firmware-visible state, but this header does not determine reset values, access permissions, write-one-to-clear behavior, or side effects. Those semantics must come from the register database, hardware documentation, or consuming driver code.

## Dependencies

This chunk depends on the surrounding generated header namespace. It assumes the rest of `nbio_7_0_sh_mask.h` defines adjacent NBIO register fields with the same naming convention and that companion offset/address headers define the corresponding register addresses.

The visible macros are likely consumed through AMDGPU NBIO/PCIe register helper patterns that combine a register offset macro with a field mask and shift macro. The local `rg` check for representative symbols found no direct uses outside this header under `sources/linux/drivers/gpu/drm/amd`, so these names may be included for generated-map completeness, token-pasted access patterns, or external/downstream consumers not visible in direct text search.

Important external dependencies not present in this chunk include:

- Matching register offset definitions for `BIFPLR6_2_*`, `NB_PCIEDUMMY1_2_*`, and `BIF_CFG_DEV0_RC2_*`.
- NBIO register access helpers/macros that apply masks and shifts.
- PCIe configuration and AER/DPC/ACS/VC/PM code that gives semantic meaning to the fields.
- The hardware register source database used to generate this header.

## Risks And Invariants

The primary invariant is bit-exact hardware contract fidelity. A one-bit shift or mask error can silently corrupt PCIe capability reporting, link setup, AER/DPC handling, interrupt routing, bridge-window programming, or per-lane equalization data.

Macro names are part of the API. Token-pasting consumers require exact prefixes, register names, field names, and suffixes. Renaming a field while preserving the numeric value can still break builds.

The generated naming pattern is regular but not completely uniform. For example, many status/mask/severity registers repeat the same field layout under different register names, while some fields intentionally contain repeated words such as `..._MASK__..._MASK` because the hardware field itself is named as a mask. Automated cleanup should not collapse these names.

The `BIFPLR6_2` and `BIF_CFG_DEV0_RC2` sections describe similar PCIe concepts but are distinct register namespaces. Copying masks between them can compile while targeting the wrong hardware function. One visible difference is `BIFPLR6_2_PCIE_LINK_CNTL3`, which includes `ENABLE_LOWER_SKP_OS_GEN` bits and a high reserved mask, while `BIF_CFG_DEV0_RC2_PCIE_LINK_CNTL3` in this chunk only exposes `PERFORM_EQUALIZATION`, `LINK_EQUALIZATION_REQ_INT_EN`, and a broad reserved field.

Reserved masks are exported in several groups. Consumers should avoid writing arbitrary values into reserved bits unless the existing driver pattern or hardware documentation says they are safe.

The line range ends mid-register group at `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`. Any local validation that expects every visible shift to have its visible mask in the same chunk must account for the next chunk.

## Unresolved Cross-Chunk References

- Lines before 100121 contain the start of `BIFPLR6_2_LINK_STATUS2` and earlier `BIFPLR6_2` PCIe capability fields.
- Lines after 102528 contain the rest of `BIF_CFG_DEV0_RC2_PCIE_LANE_11_EQUALIZATION_CNTL`, later lane equalization controls, and the remaining `BIF_CFG_DEV0_RC2`/subsequent NBIO field definitions.
- The corresponding offset header and base-address definitions are outside this chunk, so absolute register addresses cannot be resolved here.
- Runtime code that reads, writes, clears, or interprets these fields is outside this chunk; access width, locking, ordering, and side-effect semantics are not visible.
- The authoritative generated-register source is not present, so this chunk cannot independently prove whether every reserved bit, ESM rate, or PCIe capability bit matches the ASIC specification.

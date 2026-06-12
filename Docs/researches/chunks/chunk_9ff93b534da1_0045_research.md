# Chunk Research: chunk_9ff93b534da1_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 108293-110724

## Scope

This chunk is a data-only slice of the generated AMD NBIO 2.3 shift/mask register header. It contains C preprocessor constants for PCI configuration-space bitfields under `BIF_CFG_DEV0_EPF0_*`, focused on SR-IOV-style virtual functions `VF13` through `VF17` for endpoint function `DEV0_EPF0`.

The range starts inside `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS`: the `__SHIFT` definitions for that register are immediately before the chunk, while this chunk begins with its `_MASK` definitions. It then completes the remaining visible PCIe advanced-error, ATS, and ARI definitions for `VF13`, contains complete repeated PCI/PCIe capability blocks for `VF14`, `VF15`, and `VF16`, and begins the `VF17` block through only the first two masks of `VF17_1_PCIE_CAP`.

There are no functions, structs, enums, inline helpers, includes, or executable statements in this range. The visible API is entirely generated `#define` symbols.

## APIs And Data Defined

- The exported API consists of 2,136 visible `#define` constants across 285 visible register names.
- Symbol names follow the generated pattern `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT` for bit positions and `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK` for bit masks.
- All constants are compile-time numeric literals, usually hex values with an `L` suffix. Width varies by register: 8-bit PCI header fields use masks such as `0xFFL`, 16-bit capability/control/status fields use masks such as `0xFFFFL` or subfields within that width, and 32-bit BAR/log/table fields use masks such as `0xFFFFFFFFL`.

The visible register families are:

- `VF13` tail: completes advanced error reporting for one virtual function, including uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four TLP header log dwords, four TLP prefix log dwords, ATS enhanced capability/cap/control, and ARI enhanced capability/cap/control.
- `VF14`, `VF15`, and `VF16`: full repeated PCI configuration-space and PCIe capability field layouts from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF17` head: PCI identity/header fields from `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, six BARs, subsystem adapter ID, ROM base, capability pointer, interrupt/min/max latency fields, `PCIE_CAP_LIST`, and the first visible portion of `PCIE_CAP`.

Major capability groups repeated in each full VF block include:

- Standard PCI header fields: vendor/device IDs, command/status, class code bytes, cache line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, subsystem IDs, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- PCIe capability: capability list header, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, second-generation device/link capability/control/status registers.
- MSI and MSI-X capability layouts: MSI capability list and message control, low/high address, data, mask, 64-bit data/mask, pending bits, MSI-X message control, table, and PBA.
- Vendor-specific PCIe extended capability: enhanced capability list, VSEC header, and two scratch registers.
- Advanced Error Reporting: AER enhanced capability list; uncorrectable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, and TLP prefix blocked errors; correctable status/mask bits for receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory non-fatal, internal correctable error, and header-log overflow.
- ATS and ARI extended capabilities: enhanced capability-list headers, ATS invalidate queue and ATC enable controls, and ARI multifunction/ACS function group controls.

## Control Flow

This chunk has no runtime control flow. The constants are consumed by other C code at compile time to construct or decode register fields.

The typical consuming flow is:

1. A user of NBIO 2.3 PCI configuration registers includes `nbio_2_3_offset.h` for `cfgBIF_CFG_DEV0_EPF0_VF<N>_1_*` addresses and this file for matching field masks and shifts.
2. Register helper macros or handwritten code select an address such as `cfgBIF_CFG_DEV0_EPF0_VF14_1_DEVICE_CNTL` and compose, test, or extract fields with symbols such as `BIF_CFG_DEV0_EPF0_VF14_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `..._MASK`.
3. The resulting value is used for config-space or indirect NBIO register reads/writes.

Bad constants here can indirectly alter later control flow in consumers. For example, a wrong status mask can make a polling loop believe a PCIe error, link state, MSI state, or transaction-pending state is clear or set when it is not; a wrong control mask can make writes affect the wrong PCIe control bits.

## State And Data Effects

- The header itself has no mutable software state and performs no reads or writes.
- Its constants define the software contract for NBIO PCI configuration-space field layout for virtual functions. Runtime state affected by consumers includes PCI command enables, error-reporting enables, payload/read-request sizing, link power/control fields, MSI/MSI-X configuration, AER masks/severity/status, ATS ATC enable state, and ARI function-group state.
- Full-width fields expose raw register payloads for BARs, CardBus CIS pointer, ROM base, MSI masks/pending bits, MSI-X table/PBA, AER header logs, TLP prefix logs, and vendor-specific scratch dwords.
- Some fields represent control bits that can initiate side effects when written, notably `INITIATE_FLR`, MSI/MSI-X enables and masks, AER masks/severity bits, ATS `ATC_ENABLE`, and ARI enable/function-group fields.
- Status/error fields such as AER status, PCI/PCIe status, device status, link status, MSI pending, and header-log overflow are hardware-observed state. Their exact clear semantics are not encoded by this header and must come from the hardware spec or consuming code.

## Dependencies

- The matching address/offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. It defines `cfgBIF_CFG_DEV0_EPF0_VF14_1_*`, `cfgBIF_CFG_DEV0_EPF0_VF15_1_*`, `cfgBIF_CFG_DEV0_EPF0_VF16_1_*`, and neighboring VF address constants corresponding to the mask/shift symbols here.
- Consumer code depends on exact generated spelling. The `VF<N>_1` token, register token, field token, and `__SHIFT`/`_MASK` suffixes are part of the macro API and are likely used by token-pasting register helpers.
- PCI/PCIe semantic dependencies are external to this generated header: PCI config command/status layout, PCI Express capability structure, MSI/MSI-X, AER, ATS, and ARI register definitions determine what each bit means.
- The chunk belongs to a much larger generated ASIC register family. Neighboring chunks contain the prior `VF13` definitions and the later remainder of `VF17`; this range alone is not a complete per-file map.

## Risks And Invariants

- Numeric fidelity is the main invariant. A shifted or mistyped mask can compile cleanly but cause hardware programming, error handling, or status decoding to target the wrong bit.
- Every field's `_MASK` must match its `__SHIFT` and intended field width. Multi-bit fields such as `DEVSEL_TIMING`, payload size, read request size, link speed/width, MSI multi-message count, VSEC length, AER first error pointer, ATS queue depth/STU, and ARI next function number are especially sensitive to width mistakes.
- The three complete blocks for `VF14`, `VF15`, and `VF16` are structurally duplicated. A divergence between corresponding registers should be treated as suspicious unless documented by hardware generation data.
- The range starts mid-register and ends mid-block. Validation tools must not flag missing `VF13_1_PCIE_UNCORR_ERR_STATUS__*__SHIFT` symbols or missing later `VF17` fields as absent from the file without checking adjacent chunks.
- MSI address/data/mask fields have overlapping/adjacent config offsets in the matching offset file; field name selection matters because `_64` and non-`_64` variants are distinct API symbols even when they map near the same capability layout.
- AER status/mask/severity registers share nearly identical field names but different semantics. Selecting `*_STATUS`, `*_MASK`, or `*_SEVERITY` incorrectly can turn a status test into a configuration write target or alter reporting behavior.
- Many status-like fields may be write-one-to-clear or otherwise side-effectful in hardware, but that is not visible in the generated mask header. Consumers should avoid generic read-modify-write assumptions without register-specific semantics.
- Manual edits are high risk because this file is generated register metadata. Corrections should normally be made in the authoritative register database or generator input, then regenerated consistently with `nbio_2_3_offset.h`.

## Unresolved Cross-Chunk References

- Lines before 108293 contain the opening portion of `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS`, including all visible `__SHIFT` definitions for that register and earlier `VF13` PCI/PCIe capability fields.
- Lines after 110724 complete `VF17_1_PCIE_CAP`, define `VF17_1_DEVICE_CAP`, `VF17_1_DEVICE_CNTL`, and continue through the rest of the `VF17` capability and AER/ATS/ARI block.
- Runtime users of these specific `BIF_CFG_DEV0_EPF0_VF<N>_1_*` macros are outside this chunk. This report identifies the compile-time register-field API, not the actual access paths, locking, sequencing, or reset handling used by the driver.
- The generator source and source register database are not visible here, so reset values, access permissions, reserved-bit rules, write-one-to-clear behavior, and ASIC errata remain external.
- Complete validation requires correlating this file with the matching `nbio_2_3_offset.h` addresses and any local register-access helper macros that paste `_MASK` and `__SHIFT` names.

# Chunk Research: chunk_4f2755d2e60a_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 14762-17205

## Scope

This chunk is a middle slice of the generated NBIO 7.11.0 shift/mask header for AMDGPU NBIF/BIF PCI configuration registers. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include guards are introduced in this range.

The visible macros define bit positions and bit masks for PCI/PCIe configuration-space fields. The range starts in the middle of `BIF_CFG_DEV2_EPF5_LINK_CAP`, covers the rest of the `DEV2_EPF5` block, the complete `DEV2_EPF6` block, and the beginning of the `DEV0_EPF5` block through the first three fields of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`. Comments show address-block transitions at `nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `BIF_CFG_<device>_<function>_<register>__<field>__SHIFT` and `BIF_CFG_<device>_<function>_<register>__<field>_MASK`.
- The chunk contains 2,146 visible `#define` lines: 1,070 `__SHIFT` definitions and 1,076 `_MASK` definitions across 293 visible register-name groups. The mask/shift count is uneven because the requested range begins and ends inside register groups.
- Macro values are numeric bit positions, usually small hex integers such as `0x0`, `0x4`, or `0x1f`, and bit masks with an `L` suffix such as `0x00000010L` or `0xFFFFFFFFL`.
- `DEV2_EPF5` coverage includes PCIe link control/status/capability 2 registers, MSI/MSI-X registers, SATA capability and IDP registers, vendor-specific extended capability registers, AER status/mask/severity/log registers, BAR enhanced capability controls, power budgeting, DPA, ACS, PASID, ARI, and RTR data registers.
- `DEV2_EPF6` is covered as a full repeated endpoint-function block. It starts with conventional PCI configuration fields such as vendor/device IDs, command/status, class/revision, BARs, ROM base, capability pointers, interrupt/min/max latency fields, then continues through PMI, PCIe capability, device/link capability/control/status, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and RTR fields.
- `DEV0_EPF5` starts another endpoint-function block. It covers conventional PCI config fields, PMI, USB-related fields `SBRN`, `FLADJ`, and `DBESL_DBESLD`, PCIe device/link capability/control/status, MSI/MSI-X, SATA, vendor-specific, AER status/mask/severity, and ends inside AER capability-control fields.
- Common PCIe field families are repeated with identical bit positions across endpoint functions: command/status bits, `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, link speed/width, MSI enable/count/address/data fields, uncorrectable/correctable error status and mask bits, ECRC capability/enable bits, ACS source validation/P2P controls, PASID enable/execution/privileged-mode controls, and ARI next-function/function-group fields.

## Control Flow

There is no runtime control flow in this chunk. It influences driver behavior only through code that includes this header and uses the generated constants in register read/modify/write operations.

The usual consuming flow is:

1. NBIO/PCIe driver code includes this generated `*_sh_mask.h` together with matching address/offset headers.
2. Callers read a register value from PCI configuration or MMIO-backed config space.
3. A field is extracted with the visible `_MASK` and `__SHIFT` macros, or a new value is composed by shifting into position and masking.
4. The driver writes the modified register value back through NBIO/PCIe register access helpers.

Because this file only supplies bit layout, it does not decide when errors are handled, links are retrained, MSI/MSI-X is enabled, or capabilities are advertised. Those decisions live in consumers outside this chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe mutable hardware and PCI configuration state for endpoint functions `DEV2_EPF5`, `DEV2_EPF6`, and `DEV0_EPF5`.
- State represented here includes PCI command/status enables, error reporting, power-management capability and control, PCIe device and link capabilities, link control/status, MSI/MSI-X configuration, BAR control, SATA extended capability data, vendor-specific scratch fields, AER status/mask/severity/log registers, power budgeting, dynamic power allocation substates, ACS access-control policy, PASID/ARI features, and RTR data.
- Several fields are status or log oriented, such as link training, downstream component presence, AER uncorrectable/correctable status, header logs, TLP prefix logs, DPA status, and message-received indicators.
- Other fields are control or enable bits, such as `RETRAIN_LINK`, `CLOCK_POWER_MANAGEMENT_EN`, `LTR_EN`, MSI/MSI-X enables and masks, ECRC generation/check enables, ACS enables, PASID enable, and ARI MFVC/function-group controls.

## Dependencies

- This header depends on the generated NBIO 7.11.0 register naming scheme used throughout AMDGPU. Token-pasting consumers expect the exact `BIF_CFG_*__FIELD__SHIFT` and `BIF_CFG_*__FIELD_MASK` spellings.
- Register addresses and offsets are not defined here. Consumers need the corresponding NBIO address/offset header for `nbio_7_11_0` to locate the registers that these masks describe.
- Field semantics follow PCI, PCIe, MSI/MSI-X, AER, ACS, PASID, ARI, power budgeting, DPA, and SATA extended capability layouts, plus AMD vendor-specific registers.
- Runtime access depends on AMDGPU NBIO/PCIe register access code outside this header. This chunk only provides constants for those helpers.
- The repeated endpoint-function blocks depend on surrounding chunks for complete coverage of adjacent functions and for any register groups split by chunk boundaries.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can make consumers read or update the wrong hardware field while still compiling cleanly.
- `_MASK` and `__SHIFT` definitions must stay paired by register and field. Automated checks must account for this chunk starting after the `BIF_CFG_DEV2_EPF5_LINK_CAP__*__SHIFT` lines and ending before the remaining `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL` fields.
- Repeated `DEV2_EPF5`, `DEV2_EPF6`, and `DEV0_EPF5` blocks are intentionally similar. Copy/paste or regeneration drift in only one endpoint function can create subtle per-function behavior differences.
- Masks with names ending in `_MASK_MASK`, such as `BIF_CFG_DEV2_EPF5_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, are expected because the register name and field name both contain "MASK"; they should not be normalized manually.
- Many registers expose write-sensitive control bits, interrupt mask bits, and error-status bits. Incorrect use by consumers can disable error reporting, misconfigure MSI/MSI-X, corrupt PCIe capability advertisement, or alter link/power-management behavior.
- Full-width masks such as `0xFFFFFFFFL` describe entire data/log/scratch registers and should not be treated as reserved-free payloads without checking the specific register semantics.

## Unresolved Cross-Chunk References

- Lines before 14762 contain the start of `BIF_CFG_DEV2_EPF5_LINK_CAP`, including its field `__SHIFT` definitions and early masks. This chunk begins only at `PM_SUPPORT_MASK`.
- Lines after 17205 contain the rest of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`, including ECRC check and multi-header received fields, plus the remainder of the `DEV0_EPF5` block and later address blocks.
- The matching NBIO 7.11.0 offset/address header is required to map these field constants to actual register addresses.
- Runtime users that program PCIe links, MSI/MSI-X, AER, ACS, PASID, ARI, DPA, or power-budget state are outside this chunk, so access ordering, locking, reset handling, and hardware side effects cannot be verified here.
- The generator or register database that produced this header is not visible in the requested range; authoritative reserved-bit policy and endpoint-function availability must be checked outside the chunk.

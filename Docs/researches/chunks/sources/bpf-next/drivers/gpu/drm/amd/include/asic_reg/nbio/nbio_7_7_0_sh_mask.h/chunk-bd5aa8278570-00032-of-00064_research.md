## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a partial view of a generated AMD NBIO 7.7.0 register bitfield mask/shift header. It provides C preprocessor constants for extracting and setting fields in PCIe/NBIO registers, using the naming pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

**Purpose and Role**

The visible content maps hardware register fields to bit positions and bit masks for AMD GPU PCIe/NBIO blocks. It is not executable logic; it is ABI/hardware-interface source data used by driver code to program or inspect device registers consistently.

The chunk covers several PCIe-related register families:

- `BIFPLR4_0_*`: PCIe enhanced capability, Data Link Feature, 16GT/32GT link status/control, margining, CCIX, and ESM-related fields.
- `BIFP0_0_*`: PCIe port 0 control/status fields under `addressBlock: nbio_pcie0_bifp0_pciedir_p`.
- `BIFP1_0_*`: beginning of corresponding PCIe port 1 fields under `addressBlock: nbio_pcie0_bifp1_pciedir_p`.

**Important Symbols and Configuration**

Important visible groups include:

- PCIe capability list encodings:
  - `*_CAP_LIST__CAP_ID`
  - `*_CAP_LIST__CAP_VER`
  - `*_CAP_LIST__NEXT_PTR`

- Data Link Feature capability/status:
  - `BIFPLR4_0_DATA_LINK_FEATURE_CAP__LOCAL_DLF_*`
  - `BIFPLR4_0_DATA_LINK_FEATURE_STATUS__REMOTE_DLF_*`

- Link equalization and speed status:
  - `BIFPLR4_0_LINK_STATUS_16GT__EQUALIZATION_*`
  - `BIFPLR4_0_LINK_CAP_32GT__*`
  - `BIFPLR4_0_LINK_CNTL_32GT__*`
  - `BIFPLR4_0_LINK_STATUS_32GT__*`

- Per-lane equalization controls:
  - `BIFPLR4_0_LANE_0_EQUALIZATION_CNTL_16GT` through lane 15.
  - `BIFPLR4_0_ESM_LANE_0_EQUALIZATION_CNTL_20GT/25GT` through lane 15.

- PCIe margining:
  - `BIFPLR4_0_MARGINING_PORT_CAP`
  - `BIFPLR4_0_MARGINING_PORT_STATUS`
  - `BIFPLR4_0_LANE_N_MARGINING_LANE_CNTL`
  - `BIFPLR4_0_LANE_N_MARGINING_LANE_STATUS`

- CCIX/ESM:
  - `BIFPLR4_0_PCIE_CCIX_CAP`
  - `BIFPLR4_0_PCIE_CCIX_ESM_REQD_CAP`
  - `BIFPLR4_0_PCIE_CCIX_ESM_STATUS`
  - `BIFPLR4_0_PCIE_CCIX_ESM_CNTL`

- PCIe port control and transaction/link-layer fields:
  - `BIFP0_0_PCIEP_PORT_CNTL`
  - `BIFP0_0_PCIE_TX_REQUESTER_ID`
  - `BIFP0_0_PCIE_ERR_CNTL`
  - `BIFP0_0_PCIE_RX_CNTL`
  - `BIFP0_0_PCIE_TX_REPLAY`
  - `BIFP0_0_PCIE_TX_CREDITS_*`
  - `BIFP0_0_PCIE_FC_*`

- Link controller controls:
  - `BIFP0_0_PCIE_LC_CNTL` through `LC_CNTL12`
  - `BIFP0_0_PCIE_LC_SPEED_CNTL`
  - `BIFP0_0_PCIE_LC_SPEED_CNTL2`
  - `BIFP0_0_PCIE_LC_LINK_WIDTH_CNTL`
  - `BIFP0_0_PCIE_LC_L1_PM_SUBSTATE*`
  - `BIFP0_0_PCIE_LC_SAVE_RESTORE_*`

**Dependencies**

No includes or external dependencies are visible in this chunk. The only dependency is the C preprocessor. The macros are intended to be consumed by C driver code that reads/writes hardware registers and applies these masks/shifts.

**Integration Notes**

This file is part of AMD DRM GPU register definitions. The visible constants are likely paired with another register-offset header, since this chunk only defines field masks and shifts, not register addresses. Driver code can combine an address macro from a companion header with these field macros to perform register updates.

The `BIFP0_0_*` and `BIFP1_0_*` sections show replicated register layouts for different PCIe port instances, which helps avoid sharing one macro namespace across hardware blocks with separate register addresses.

**Risks**

- The chunk begins mid-token (`x00000010L`) and ends mid-definition (`BIFP1_0_PCIE_RX_`), so it is not independently valid C as shown.
- These constants encode hardware ABI. A wrong mask or shift can silently corrupt register programming.
- Several field names already contain `MASK`, producing macros such as `...MASK__SHIFT` and `...MASK_MASK`; this is intentional-looking naming but easy to misread in audits.
- Many repeated lane macros differ only by lane number. Mechanical generation reduces manual errors, but copy/generation mistakes would be hard to spot visually.
- Values use `L` suffixes, so consumers should avoid assumptions about signedness/width when combining with wider integer types.

**Study Notes**

Read this as hardware schema, not algorithmic code. The key skill is grouping macros by register prefix, then treating each `__SHIFT`/`MASK` pair as the authoritative bitfield layout. For behavior, look for driver code that references these symbols, especially around PCIe link training, ESM, CCIX, margining, ASPM/L1 substates, error injection, and flow-control credit handling.

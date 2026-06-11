## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a register-field macro table for AMD NBIO 7.7.0 PCIe/config-space blocks. It does not implement logic; it encodes bit positions and masks used by low-level driver code to read/write hardware registers safely. The visible portion is dominated by `BIFPLR3_1_*` and `BIFPLR4_1_*` fields, with `__SHIFT` and `__MASK` pairs for each register bitfield.

Important visible symbol groups:
- `BIFPLR3_1_PCIE_UNCORR_ERR_*`, `...CORR_ERR_*`, `...ADV_ERR_CAP_CNTL`, `...ROOT_ERR_*`: PCIe Advanced Error Reporting fields for status, masking, severity, root error handling, and logged headers/prefixes.
- `BIFPLR3_1_PCIE_ACS_*`, `...MC_*`, `...L1_PM_SUB_*`, `...DPC_*`, `...RP_PIO_*`: Access Control Services, multicast, L1 PM substates, Downstream Port Containment, and root-port PIO error logging/control.
- `BIFPLR3_1_PCIE_ESM_*`, `...CCIX_*`, `...DLF_*`, `...16GT/32GT_*`, per-lane `...EQUALIZATION_CNTL_*`, `...MARGINING_*`: higher-speed link training/equalization, extended speed mode/CCIX capability exposure, data link features, and per-lane tuning/margining controls.
- `BIFPLR4_1_*`: conventional PCI/PCIe config-space layout for another address block, including vendor/device IDs, command/status, bridge windows, ROM base, power management, PCIe device/link/slot/root capabilities, MSI, and related control/status fields.

Dependencies and integration role:
- This header is consumed by register access code elsewhere; the chunk only provides field metadata, not register addresses or accessors.
- The `addressBlock:` comments indicate integration points for distinct hardware config blocks (`nbio_pcie1_bifplr4_cfgdecp` is explicitly visible).
- Driver code using this file will combine these masks/shifts with raw register values from MMIO or config-space helpers to program PCIe behavior, error reporting, equalization presets, hotplug/slot controls, power states, and MSI.

Risks and maintenance concerns:
- The file is highly repetitive and appears machine-generated; correctness depends on exact naming and bit values, so hand edits are risky.
- The chunk begins mid-definition (`R_ERR_MASK__UNCORR_INT_ERR_MASK__SHIFT ...`), confirming this is only a partial view; any local interpretation should account for missing surrounding register groups.
- Misapplying a `BIFPLR3_1_*` field to a `BIFPLR4_1_*` register, or mixing `__SHIFT` from one field with another field’s `__MASK`, would silently program wrong hardware bits.
- Many capabilities are speed- or protocol-specific (`16GT`, `20GT`, `25GT`, `32GT`, `CCIX`, `ESM`); callers must gate usage on actual hardware support rather than assuming all fields are valid on every platform.

Study notes:
- Treat the file as a schema: register name -> field name -> shift/mask constants.
- The cleanest way to navigate it is by feature family: AER, ACS, DPC, lane equalization, margining, then PCIe config-space capabilities.
- `BIFPLR3_1_*` in this chunk is mostly extended PCIe capability/control surface; `BIFPLR4_1_*` is more recognizably standard PCI/PCIe config header/capability space.
- Because no helper macros/functions are visible here, understanding real behavior requires pairing these constants with the call sites that read/write the corresponding registers.

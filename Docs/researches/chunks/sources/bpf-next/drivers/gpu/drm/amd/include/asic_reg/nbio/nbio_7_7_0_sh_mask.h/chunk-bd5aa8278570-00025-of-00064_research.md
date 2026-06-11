## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO register field header. It defines C preprocessor constants for register bit shifts and masks in PCI/PCIe configuration-space blocks for NBIO 7.7.0, mainly `BIF_CFG_DEV1_EPF1_0_*` and `BIF_CFG_DEV2_EPF0_0_*`. The visible content is declarative: no functions, structs, control flow, or runtime logic.

Important symbol pattern:

- Each field has `__SHIFT` and `__MASK` macros, e.g. `BIF_CFG_DEV2_EPF0_0_COMMAND__BUS_MASTER_EN__SHIFT` and `..._MASK`.
- Register groups mirror PCI/PCIe config concepts: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, capability list pointers, MSI/MSI-X, PCIe device/link capability/control/status, AER, ACS, PASID, ARI, DPA, LTR, DLF, 16GT PHY, and lane equalization/margining.
- Address block comments identify generated register namespaces, such as `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`.

Dependencies are implicit rather than expressed in this chunk. Consumers are expected to include this header from AMDGPU/NBIO code and combine masks/shifts with register read-modify-write helpers defined elsewhere. The macros use integer literals with `L` suffix and assume callers know the corresponding register addresses from a companion address header or register access layer.

Integration role: this file is ABI/hardware-interface relevant. It maps software names to fixed hardware bit layouts for AMD GPU NBIO PCIe configuration registers. Driver code can use these constants to inspect capabilities, enable/disable features, parse error status, configure link behavior, handle MSI/MSI-X metadata, and interact with per-lane equalization or margining state.

Risks and gotchas:

- This is a partial chunk: it starts mid-definition from a prior lane-15 margining status block and ends mid-symbol at `#define BIF_CFG_DEV2`, so surrounding include guards, file generation metadata, companion address macros, and remaining lane definitions are not visible.
- Many blocks are near-duplicates across device/function namespaces. Copy/paste or generator mistakes would be hard to notice manually but could silently target the wrong device/function macro prefix.
- Width-sensitive fields need correct masking and shifting; using a mask from `DEV1_EPF1` with a `DEV2_EPF0` register would compile but be semantically wrong.
- Several macros represent write-sensitive PCIe controls/status bits, including FLR, AER, ACS, PASID, DPA, link training/equalization, and margining. Driver code must respect hardware semantics not encoded here.
- Reserved fields are still exposed as masks in places, such as `DEVICE_STATUS2__RESERVED_MASK` and 16GT reserved capability/control registers; callers should avoid treating these as configurable capabilities without external documentation.

Study notes:

- Read macro names as `REGISTER__FIELD__SHIFT/MASK`.
- Use the `addressBlock` comments to group related register namespaces.
- For PCIe feature work, focus on the visible capability families: MSI/MSI-X for interrupts, AER for error reporting, ACS/PASID/ARI for isolation/addressing, LTR/DPA/power budget for power management, and equalization/margining for link training/debug.
- This header provides bit layout only; behavior, ordering, locking, and register access safety must be studied in the driver files that consume these macros.

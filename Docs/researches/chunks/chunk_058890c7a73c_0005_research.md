# Chunk Research: chunk_058890c7a73c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`  
Line range: 11695-14591

## Scope

This chunk is a generated AMD NBIO 7.0 register-default header region. It contains 2,801 C preprocessor `#define` constants ending in `_DEFAULT`, with no functions, types, data objects, includes, or executable statements. The constants provide reset/default values for PCIe configuration-space blocks, root-complex and endpoint functions, RCC blocks, BIF PF/VF control blocks, GDC, SYSDEC, SYSHUB, strap, and MMIO index/data aliases.

The chunk begins inside an already-open `smnBIFPLR3_2` PCIe root-port block and ends inside an `mmEP_PCIE` endpoint block, so both boundaries depend on adjacent chunks for full block context.

## Visible Address Blocks

- Partial incoming `smnBIFPLR3_2_*` root-port defaults are visible from line 11695 until the next block marker at line 11826.
- `nbio_pcie0_bifplr4_cfgdecp` and `nbio_pcie0_bifplr5_cfgdecp` define complete `smnBIFPLR4_2_*` and `smnBIFPLR5_2_*` root-port PCIe configuration defaults.
- `nbio_pcie0_bifplr6_cfgdecp` defines `smnBIFPLR6_2_*` root-port PCIe defaults, followed by a small `nbio_iohub_nb_pciedummy1_pciedummy_cfgdec` dummy config block.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` define root-complex PCIe config defaults for `smnBIF_CFG_DEV0_RC2_*` and `smnBIF_CFG_DEV1_RC2_*`.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` through `dev0_epf7` define endpoint-function config defaults. EPF0 and EPF1 are longer than EPF2-EPF7 because they include ATS, Page Request, PASID, TPH requester, multicast, LTR, SR-IOV, and GPU IOV vendor-specific shadow/mailbox/framebuffer/scheduler defaults.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` through `dev1_epf2` define additional endpoint-function defaults for device 1.
- The lower portion contains `smnBIF_BX_PF1_*`, `smnGDC1_*`, `smnRCC_*`, and matching unprefixed `mm*` default aliases for SYS, SYSHUB, strap, and endpoint PCIe registers.

## APIs And Constants

The exported surface is a preprocessor macro API. Consumers can use symbolic constants such as `smnBIFPLR4_2_DEVICE_CNTL_DEFAULT`, `smnBIF_CFG_DEV0_EPF0_3_PCIE_SRIOV_SYSTEM_PAGE_SIZE_DEFAULT`, `smnBIF_BX_PF1_BX_RESET_EN_DEFAULT`, or `mmEP_PCIE_CNTL_DEFAULT` when initializing, comparing, documenting, or generating register reset values.

The naming convention encodes:

- Address space/prefix: `smn` for SMN-addressed constants, `mm` for MMIO-style constants.
- Logical block: for example `BIFPLR`, `BIF_CFG_DEV*_RC`, `BIF_CFG_DEV*_EPF*`, `RCC_EP`, `BIF_BX_PF`, `GDC`, `SYSHUB`.
- Register name: for example `DEVICE_CNTL`, `LINK_STATUS`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_DPA_STATUS`, `BIF_DOORBELL_GBLAPER1_LOWER`.
- Suffix: `_DEFAULT` marks the literal reset/default value.

Notable visible default patterns include:

- Root-port blocks commonly use PCIe capability defaults such as `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `DEVICE_CNTL_DEFAULT 0x00002810`, `LINK_CAP_DEFAULT 0x00011c03`, `LINK_CAP2_DEFAULT 0x0000000e`, and `LINK_CNTL2_DEFAULT 0x00000003`.
- Root-complex blocks use `PCIE_CAP_DEFAULT 0x00000042`, `LINK_STATUS_DEFAULT 0x00002001`, MSI message control `0x00000080`, VC0 resource status `0x00000000`, and AER capability list `0x20020000`.
- Endpoint-function blocks use endpoint-like defaults such as `DEVICE_CAP_DEFAULT 0x10000000`, `LINK_STATUS_DEFAULT 0x00000001`, MSI control `0x00000080`, BAR enhanced capability list `0x24000000`, BAR1 control `0x00000020`, DPA status `0x00000100`, ACS enhanced capability list `0x2b000000`, and ARI enhanced capability list `0x33000000`.
- DPA power allocation defaults appear both in config-space endpoint blocks as zeroes and in RCC/MMIO endpoint blocks as descending values `0x000000fa`, `0x000000c8`, `0x00000096`, `0x00000064`, `0x0000004b`, `0x00000032`, `0x00000019`, `0x0000000a`.
- BIF PF defaults include non-zero reset, BACO timing, VDDGFX aperture, doorbell aperture, HDP flush remap, GPUIOV config size, and pad-control defaults.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the header. That order groups macros by generated `addressBlock` comments, which is significant for human review and for any generator or validation script that expects block adjacency.

The effective "flow" for a consumer is compile-time name substitution: a C file or another header includes this file, references a `_DEFAULT` macro, and the preprocessor replaces the macro with the literal hexadecimal value.

## State

No mutable state is declared. The chunk models hardware reset/default state as immutable compile-time constants. The state domains represented here include:

- PCI and PCIe configuration identity, command/status, bridge, BAR, capability-list, MSI/MSI-X, AER, VC, ACS, ARI, ATS, PASID, Page Request, TPH, LTR, SR-IOV, and vendor-specific registers.
- Root-complex, endpoint-function, root-port, dummy-device, RCC upstream/downstream, BIF PF/VF, GDC, SYSDEC, SYSHUB, and MMIO-index/data default values.
- Firmware/BIOS scratch defaults and graphics MMIO register CAM/remap defaults.
- Doorbell, HDP flush, mailbox, BACO, VDDGFX aperture, pad-control, and GPUIOV sizing defaults.

Most defaults are zero. The non-zero values are the operationally important entries because they encode reset enables, default capability links, PCIe link state, interrupt-line sentinel values, BAR controls, DPA allocation tables, bus-control defaults, and hardware aperture/remap defaults.

## Dependencies

The direct dependency is the C preprocessor. This chunk does not include other headers or refer to C symbols, but its macro names depend on the generated AMD ASIC register naming scheme used across the surrounding NBIO header set.

Likely consumers, inferred from the path and macro form, are AMDGPU NBIO/PCIe initialization, debug, register dump, or generated register-table code that needs reset/default values matching `nbio_7_0` register definitions. Exact consumers are outside this chunk.

The constants are also implicitly coupled to companion address and bitfield-mask headers for the same ASIC generation. This file gives default values only; it does not define register offsets, field shifts, masks, or access methods.

## Risks

- Generated-header drift is the main risk. A wrong literal compiles cleanly but can misdocument or misinitialize PCIe/NBIO behavior.
- Boundary splitting risk is present because the chunk starts inside `smnBIFPLR3_2` and ends inside `mmEP_PCIE` defaults. A per-file merge must preserve adjacent chunk context to avoid treating partial blocks as complete.
- Many repeated endpoint blocks differ by small values and capability coverage. Mechanical edits can accidentally copy a root-port, root-complex, or endpoint default into the wrong block while preserving valid C syntax.
- Several important non-zero defaults are easy to miss among zero-heavy data: link capability/status values, MSI control, AER masks/severities, BAR controls, DPA status/allocation, `BIF_BX_PF1_BX_RESET_EN_DEFAULT`, VDDGFX apertures, doorbell apertures, HDP remap flush controls, and pad controls.
- Duplicate logical blocks appear in both `smn...` and `mm...` forms. A consumer must choose the correct address space; these are not interchangeable even when register names and values look parallel.
- There is no type checking or field-level validation in the header. Any mismatch between macro names, default values, and companion register offsets/masks would only be caught by hardware tests, generated-data validation, or careful review.

## Unresolved Cross-Chunk References

- The start of the `smnBIFPLR3_2_*` block is in the previous chunk. This report sees only the tail beginning at `ROOT_CAP_DEFAULT`.
- Earlier `BIFPLR` root-port blocks and the beginning of `BIFPLR3_2` are outside this chunk, so the full root-port sequence and any generator pattern before line 11695 must be reconciled elsewhere.
- The file-level include guard, license, generation provenance, and any initial comments are outside this chunk.
- The chunk ends at `mmPCIE_F0_DPA_SUBSTATE_PWR_ALLOC_1_DEFAULT`; the rest of the `nbio_nbif0_rcc_ep_dev0_BIFDEC1` MMIO endpoint defaults continue in a later chunk.
- Companion headers defining addresses, offsets, masks, and shifts for these default macros are outside this chunk.
- Actual driver code that reads these macros or writes the corresponding registers is outside this chunk, so usage assumptions remain inferred from naming and path only.

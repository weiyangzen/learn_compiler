# Chunk Research: chunk_7792ebb6957d_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 19674-22155

## Scope

This chunk is a generated-style C header fragment for AMD NBIO 6.1 register bitfield metadata. It exposes preprocessor constants only: each visible register field is represented as a `__SHIFT` value and a matching `__MASK` value. There are no functions, types, includes, or runtime statements in this slice.

The chunk begins in the middle of `BIF_CFG_DEV0_SWDS1_LINK_CNTL` masks and ends in the middle of `BIFC_PERF_CNTL_1`, so the first and last register blocks are incomplete within this chunk.

## API Surface

The exported API is a flat macro namespace consumed by AMDGPU/NBIO register access code. Consumers use these constants to extract, compose, and update fields in MMIO/config-space register values, usually alongside address definitions from related `*_d.h` or register offset headers.

Major visible macro families:

- `BIF_CFG_DEV0_SWDS1_*`: PCIe configuration capability fields for device 0 switch/downstream port 1, including link status/control, slot capability/control/status, MSI/SSID capability lists, vendor-specific and VC enhanced capabilities, AER uncorrectable/correctable error status/mask/severity, secondary PCIe capability fields, lane equalization controls for lanes 0-15, and ACS capability/control.
- `BIF_BX_PF3_*`: indirect MM index/data fields for PF3 in the `SYSPFVFDEC` address block.
- `BIF_BX_PF1_*`: PF1 system decode and BIF decode fields, including syshub/PCIe indirect apertures, S(B)IOS scratch registers, interrupt controls for RLC/VCE/UVD, graphics MMIO register CAM remap registers, bus/reset controls, doorbell controls, BACO controls and timers, VDDGFX range comparators, ring-buffer controls, mailbox registers, HDP coherency/flush controls, VMHV mailbox, and transaction-pending status.
- `RCC_STRAP*` and `RCC_PF_0_1_*`: RCC strap/configuration fields, including endpoint strap values, RCC error logging, doorbell aperture enable, config memory size, reserved config field, and IOV function identifier.
- `SHADOW_*`, `SUC_*`, and `SUM_*`: shadow bridge/config-space register fields and indirect index/data pairs.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, and `RCC_DWNP_DEV0_1_*`: endpoint/downstream RCC PCIe control fields, including scratch/control/config, interrupt control/status, RX/TX controls, LTR/DPA support, requester ID, error control, and link speed control.
- `MISC_*`, `INTR_LINE_*`, `OUTSTANDING_VC_ALLOC`, and `BIFC_MISC_CTRL*`: miscellaneous BIFC controls for interrupt lines, outstanding VC allocation, function/posted-request behavior, PME/FLR/error-response behavior, ATS/ATC, multi-client access, ordering, interrupt mode, and DMA read/write attributes.
- `BIFC_BME_ERR_LOG`, `BIFC_RCCBIH_BME_ERR_LOG`, and `BME_DUMMY_CNTL_0`: bus-master-enable error logging and dummy response status fields per function.
- `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` through `_F6_F7`: per-function DMA attribute override fields for request attributes, ID-based ordering, passthrough, snoop behavior, virtual channel, and function numbers.
- `NBIF_*_VWR_*`, `SMN_MST_*`, `NBIF_MGCG_CTRL_LCLK`, and `NBIF_DS_CTRL_LCLK`: virtual-wire change/reset/trigger controls, SMN master controls, multi-transaction ID disable bits, LCLK clock gating, and deep-sleep control.
- `BIFC_THT_CNTL`, `BIFC_HSTARB_CNTL`, `BIFC_GSI_CNTL`, `BIFC_PCIEFUNC_CNTL`, `BIFC_SDP_CNTL_0`, and `BIFC_SDP_CNTL_1`: BIFC credit thresholds, host arbitration mode, GSI arbitration/unsupported-request behavior, PCIe function routing, and SDP disconnect hysteresis/disable controls.
- `BIFC_PERF_CNTL_0` and partial `BIFC_PERF_CNTL_1`: performance counter enables, resets, and selectors. `BIFC_PERF_CNTL_1` is only partially visible at the chunk end.

## Control Flow

There is no executable control flow. The only ordering is the source order of register blocks, which mirrors hardware/register-map grouping:

1. Continues PCIe capability definitions for `BIF_CFG_DEV0_SWDS1`.
2. Switches through generated `addressBlock` comment sections for PF, RCC, shadow, endpoint/downstream, summary, and miscellaneous blocks.
3. Ends in BIFC control/performance-counter definitions.

Downstream control flow is indirect: driver code may read a register, mask and shift field values using these macros, branch on the decoded value, or write composed values back. That behavior is outside this chunk.

## State Model

This header does not own mutable software state. It describes hardware state layout:

- `*_STATUS`, `*_ERR_STATUS`, `*_ERR_LOG`, `*_TRANS_PENDING`, `*_FLUSH_DONE`, and similar fields represent hardware-observed state or sticky status bits.
- `*_CNTL`, `*_CONTROL`, `*_MASK`, `*_SEVERITY`, `*_EN`, `*_DIS`, `*_OVERRIDE`, and `*_RST_*` fields represent software-programmable controls.
- Scratch, mailbox, indirect index/data, and base/limit fields represent hardware-visible storage or access windows shared between driver, firmware, BIOS, or virtualized functions.
- Per-function patterns (`F0` through `F7`, `PF1`, `PF3`, `DEV0`) encode virtualization/function-specific state partitions.

Bitfield definitions use hexadecimal constants with an `L` suffix. Width is inferred from mask shape and shift value rather than expressed through typed metadata.

## Dependencies

Visible dependencies are compile-time only:

- C preprocessor consumers must include this header, directly or indirectly, before using these macro names.
- The macros depend on a matching NBIO 6.1 register address/header set for the actual register offsets. This file supplies shifts/masks, not register addresses.
- Correctness depends on synchronization with AMD hardware register specifications and with sibling generated files for the same ASIC/IP version.
- The naming scheme assumes external helper macros or driver idioms that combine `REG_FIELD`, mask, and shift values; those helpers are not present in this chunk.

There are no library, kernel symbol, function-call, allocation, locking, or runtime dependency edges visible in the chunk itself.

## Risks

- Generated macro drift is the primary risk: a wrong shift or mask silently corrupts hardware register programming or status decoding.
- Boundary incompleteness is significant for this chunk. `BIF_CFG_DEV0_SWDS1_LINK_CNTL` is missing its preceding comment and shift definitions here, while `BIFC_PERF_CNTL_1` is missing its later masks and remaining fields.
- Many fields are low-level control bits for PCIe, doorbells, BACO, resets, mailbox paths, HDP flush/coherency, interrupt delivery, virtual-wire signaling, and DMA attributes. Misuse can cause hangs, lost interrupts, bad PCIe behavior, virtualization isolation faults, or power-management failures.
- Repeated lane/function blocks increase copy-generation risk. Lane equalization macros for lanes 0-15 and per-function DMA/virtual-wire fields must remain structurally consistent across all repeated instances.
- Reserved fields are exposed as masks in several blocks. Driver code should avoid treating reserved masks as safe writable feature bits unless another hardware document explicitly allows it.
- The `L` suffix may be sensitive to word size in generic C expressions. Linux register code usually normalizes this through unsigned integer operations, but ad hoc arithmetic should avoid sign/width surprises.

## Unresolved Cross-Chunk References

- Lines before 19674 are required to complete `BIF_CFG_DEV0_SWDS1_LINK_CNTL`, including the register-block comment and its visible `__SHIFT` definitions for the masks continued at lines 19674-19676.
- Lines after 22155 are required to complete `BIFC_PERF_CNTL_1`, including masks for `PERF_CNT_DMA_RD_EN` and `PERF_CNT_DMA_WR_EN` and any additional DMA performance-counter fields.
- Whole-file consumers need the paired address definitions for every register named here; this chunk does not show the corresponding offset macros.
- Any semantic interpretation of field values, reset defaults, write-one-to-clear behavior, or access restrictions is not visible in this mask/shift-only fragment and must be resolved from adjacent generated register headers or hardware documentation.

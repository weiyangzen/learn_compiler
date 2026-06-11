# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h/chunk-4fcc31730ea0-00001-of-00002_research.md` |
| 2 | 262144-470511 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h/chunk-4fcc31730ea0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4fcc31730ea0-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h`

This chunk is a generated-style AMDGPU PCIe register bitfield header for the `pcie_6_1_0` ASIC block. It contains only preprocessor constants: each register field has a `__SHIFT` and `__MASK` macro used by driver code to extract, compose, or update hardware register values. The file is guarded by `_pcie_6_1_0_SH_MASK_HEADER` and carries the AMD MIT-style license.

Important symbol families are grouped by `addressBlock` comments. The visible chunk covers DXIO identification/linkage fields, PCI config-space-like `COMMAND`, `STATUS`, `HEADER`, PCIe lane equalization controls for lanes 0-15, LTR and L1 PM substate capabilities, and a large set of PCIe port/link-control fields. Notable register groups include `PCIE_LC_*` for link controller state, speed, width, equalization, ASPM/L1 substates, save/restore, clock gating, Z10 idle, and link management events; `PCIE_RX_*` and `PCIE_TX_*` for receive/transmit error handling, sequence/replay, requester ID, credits, NAK counters, and vendor DLLP/NOP controls; and strap/configuration groups such as `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, and `PCIEP_STRAP_LC2`.

Dependencies are implicit rather than included here: this header provides masks consumed by AMDGPU register-access helpers elsewhere, likely paired with address/offset headers for the same ASIC block. There are no functions, structs, includes, or runtime logic in this chunk. The constants depend on exact hardware register layout; callers must combine them with matching register offsets and the usual read-modify-write helpers.

Its integration role is ABI/binary-tooling-relevant because these macros encode the hardware programming interface. Incorrect masks or shifts would silently corrupt PCIe link training, power management, error reporting, equalization, lane width/speed negotiation, or flow-control behavior. The `L` suffix keeps constants as long integer literals, matching the common style of AMD generated register headers.

Risks: this is dense generated data with high copy/paste similarity, especially lane equalization and per-speed equalization blocks. Manual edits are dangerous unless validated against the ASIC register specification. Some fields have names ending in `_MASK` within a register also named `*_MASK`, producing macros such as `PCIE_LC_LINK_MANAGEMENT_MASK__LINK_SPEED_UPDATE_MASK_MASK`; awkward but intentional naming. The chunk ends abruptly at `#define P`, so the provided view is incomplete and no conclusions should be drawn about the rest of `PCIE_CNTL` or file closure.

Study notes: read this as a register map, not implementation. Track each macro as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For bitfield use, values should be shifted by `__SHIFT` and masked by `__MASK`; for extraction, mask first then shift down. Pay special attention to link-speed generations: visible fields explicitly cover Gen2 through Gen5, including 8GT, 16GT, and 32GT equalization/control paths.

### Chunk 2: `chunk-4fcc31730ea0-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h`

This chunk is a hardware register bitfield header for AMD PCIe 6.1.0 ASIC support. It defines preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The file is data-only: no functions, types, control flow, or runtime logic are visible.

Important symbol groups include PCIe control/status fields (`PCIE_CNTL`, `PCIE_CNTL2`, `PCIE_RX_CNTL2/4/5`, `PCIE_CI_CNTL`, `PCIE_BUS_CNTL`), link controller state/status history (`PCIE_LC_STATE6` through `PCIE_LC_STATE11`, `PCIE_LC_STATUS1/2`), power/clock controls (`CPM_CONTROL`, `CPM_CONTROL_EXT`, `LC_CPM_CONTROL_0/1`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`), reset controls (`SWRST_*`), PCIe straps (`PCIE_STRAP_*`), PRBS test/debug counters (`PCIE_PRBS_*`), performance counters (`PCIE_PERF_*`), lane error counters, RX margining capability/settings, HIP aperture registers, and TX/RX last-TLP/tracking/status registers.

The constants encode ABI-relevant hardware layout: masks such as `0xFFFFFFFFL`, per-lane byte fields, port bitmaps, reset enable bits, strap feature enables, and multi-bit configuration fields. These are intended to be consumed by AMDGPU register access code together with matching register-address headers and helper macros that read/modify/write MMIO or indirect registers. This chunk itself has no includes or dependencies visible, but it depends conceptually on users applying the masks and shifts correctly to 32-bit register values.

Integration role is low-level hardware binding. Driver code can use these definitions to configure PCIe behavior, power gating, reset sequencing, error handling, debug capture, performance counting, feature straps, and link/lane diagnostics for the PCIe 6.1.0 block. The final `#endif` indicates this is the tail of a guarded header; the opening guard is outside this chunk.

Risks are mostly correctness and maintenance risks. A wrong mask or shift can silently program the wrong hardware bit, disable error reporting, alter reset behavior, or corrupt link/power-management sequencing. Many fields are enable/disable inversions (`*_DIS`, `*_EN`) that are easy to misuse. Several repeated register families use regular layouts, but copy-paste errors would be hard to catch without comparing against vendor register specs. The chunk also starts mid-definition (`CIE_CNTL__RX_RCB_INVALID_SIZE_DIS__SHIFT` lacks visible `#define`), so this partial view should not be treated as a complete syntactic file segment.

Study notes: read names by hierarchy: register first, field second, suffix last. `SHIFT` gives bit offset; `MASK` gives the field width and position. Repeated patterns reveal hardware organization: 16 lanes, multiple ports, TXCLK performance counter banks, reset command/control/write-enable banks, and per-port clock gating. For any modification, verify against the matching address header and hardware spec rather than deriving behavior from names alone.

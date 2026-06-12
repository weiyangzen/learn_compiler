# Chunk Research: chunk_be4f0e35d48f_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 117995-120339

## Scope

This chunk is the final segment of a generated AMD NBIO 2.3 shift/mask header. It contains 2,067 visible `#define` entries and 268 comment anchors. The content is data-only: it exports C preprocessor constants for bitfield shifts and masks, with no functions, structs, enums, inline helpers, executable statements, or runtime algorithms.

The range starts inside the `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` register definition: the `CAP_ID__SHIFT` line is just before the requested range, while `CAP_VER`, `NEXT_PTR`, and all masks are in this chunk. It then finishes the tail of `VF27`, contains complete-looking generated blocks for `VF28`, `VF29`, and `VF30`, and ends with a small `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` block for `BIF_BX_PF1_MM_INDEX`, `BIF_BX_PF1_MM_DATA`, and `BIF_BX_PF1_MM_INDEX_HI`. The final line is the header's closing `#endif`.

Visible address block boundaries:

- `VF27` tail: no local addressBlock header in this range; starts at the partial `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` definition and continues through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp`: full repeated `VF28_1` PCI config-space field layout from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf29_bifcfgdecp`: full repeated `VF29_1` PCI config-space field layout from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp`: full repeated `VF30_1` PCI config-space field layout from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF1 indexed MMIO aperture definitions at the end of the file.

## APIs And Data Defined

The public interface is a flat macro namespace consumed by C code that includes `nbio_2_3_sh_mask.h`. Each field is represented as one or both of:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

No register addresses are defined in this source chunk. The matching addresses live in the companion offset header, where the same register names appear with prefixes such as `cfgBIF_CFG_DEV0_EPF0_VF28_1_VENDOR_ID`.

The `VF28`, `VF29`, and `VF30` blocks repeat the same PCI/PCIe virtual-function register layout:

- Standard PCI header fields: vendor/device IDs, command/status, revision and class codes, cache-line and latency fields, header type, BIST, BARs, CardBus CIS pointer, subsystem IDs, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list header, PCIe capability metadata, device capability/control/status, link capability/control/status, and PCIe 2.0 device/link capability/control/status registers.
- MSI fields: capability list, enable, multiple-message capability/enable, 64-bit support, per-vector masking support, message address/data, masks, pending bits, and 64-bit variants.
- MSI-X fields: capability list, table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- Vendor-specific enhanced capability fields: enhanced capability list header, VSEC header, and two 32-bit scratch registers.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability headers, ATS invalidate queue/page/global support, STU and ATC enable, ARI capability bits, next function number, ARI function group enables, and function group selection.

The `VF27` tail covers the same late capability groups only: vendor-specific enhanced capability, AER, TLP header/prefix logs, ATS, and ARI. Its earlier PCI header, PCIe, MSI, and MSI-X definitions are outside this requested range.

The final `BIF_BX_PF1_MM_*` definitions expose an indexed register aperture:

- `BIF_BX_PF1_MM_INDEX` defines `MM_OFFSET` in bits 0-30 and `MM_APER` in bit 31.
- `BIF_BX_PF1_MM_DATA` defines a full 32-bit `MM_DATA` field.
- `BIF_BX_PF1_MM_INDEX_HI` defines a full 32-bit high-offset field.

## Control Flow

There is no runtime control flow in this chunk. The only sequence is generated declaration order:

1. A comment names a register or address block.
2. One or more `__SHIFT` macros assign bit positions.
3. Matching `_MASK` macros assign bit masks.
4. The next register comment begins the next field group.

The implied external usage flow is that AMDGPU/NBIO code includes this header with `nbio_2_3_offset.h`, selects a register offset, reads or builds a register value, applies masks and shifts to isolate or encode fields, and writes the result through PCI config or MMIO access helpers. The indexed PF1 block has the usual index/data shape: software would program an offset/aperture through `MM_INDEX` and `MM_INDEX_HI`, then use `MM_DATA` for the selected access. This file does not implement that sequence.

## State Semantics

The macros describe hardware-visible state, not software-owned storage.

- PCI command/status fields control or report VF behavior such as I/O access, memory access, bus mastering, special cycles, memory write invalidate, parity/SERR handling, interrupt disable, capability list presence, target aborts, master aborts, system errors, parity errors, and interrupt status.
- PCI identity and class fields expose vendor/device IDs, revision IDs, class codes, subsystem IDs, and header metadata.
- BAR, ROM, CardBus CIS, MSI address/data, MSI mask/pending, VSEC scratch, AER log, and TLP prefix log fields use full-width or mostly full-width masks and represent 32-bit payload registers rather than small enumerations.
- PCIe device/link capability and control fields describe payload sizing, phantom functions, extended tags, endpoint L0s/L1 latencies, role-based error reporting, link speed/width, ASPM, replay timer, link training, common clock configuration, extended sync, autonomous width/speed disable, target speed, compliance mode, de-emphasis, and equalization-related status.
- AER groups separate status, mask, and severity policy. Status bits report correctable and uncorrectable PCIe errors; mask bits suppress reporting; severity bits classify uncorrectable errors. Header logs and prefix logs capture TLP context.
- ATS fields describe invalidate queue depth, page-aligned request support, global invalidate support, STU, and ATC enable.
- ARI fields describe multifunction/ACS function group capability, next function number, function group enables, and function group selection.
- PF1 indexed MMIO fields expose an address selection state (`MM_OFFSET`, `MM_APER`, `MM_OFFSET_HI`) and a 32-bit data path (`MM_DATA`) for indirect register access.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies the corresponding register addresses and base indices. This chunk only supplies field layout.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h` may supply reset/default values for the same generated register names, but defaults are not visible here.
- Runtime consumers are expected to be AMDGPU NBIO/SOC15 register helper code, typically including this shift/mask header alongside the matching offset header and using generated register access macros.
- The field names depend on PCI and PCIe capability specifications for base config space, PCIe capability, MSI, MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI.
- Correct interpretation depends on generated ASIC register metadata and hardware documentation for access permissions, reset values, side effects, and write-one-to-clear behavior. Those properties are not encoded in these macro names.

## Risks And Invariants

- Numeric fidelity is the critical invariant. Any wrong shift or mask compiles successfully but can read or write the wrong hardware bit.
- Shift and mask pairs must remain synchronized. For example, a field shifted by `0x10` should have a mask covering the corresponding bit range, such as `0x000F0000L` or `0xFFFF0000L` depending on width.
- Repeated VF blocks are expected to remain structurally identical across `VF28`, `VF29`, and `VF30`. Generator drift in a single VF would be hard to catch by normal compilation because each macro name is distinct.
- The range starts mid-register for `VF27_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; a merged report must recover the missing `CAP_ID__SHIFT` from the previous chunk.
- PCIe AER names are similar across status, mask, and severity registers. Consumers must not confuse error observation fields with masking or severity policy fields.
- MSI and MSI-X table/PBA fields split BAR indicator low bits from offset high bits. Misusing the split can point interrupt structures at the wrong BAR or offset.
- The header does not encode read-only, write-only, sticky, or write-one-to-clear behavior. Higher-level code or hardware documentation must determine whether a field can be safely written.
- Full-width masks such as `0xFFFFFFFFL` invite whole-register writes. For hardware registers with reserved or side-effect bits, callers still need read/modify/write discipline if the register contract requires preserving unknown state.
- The final indexed MMIO aperture is powerful: incorrect `MM_OFFSET`, high offset, or aperture selection can redirect subsequent data access to the wrong underlying register.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__CAP_ID__SHIFT` and earlier `VF27` PCI header, PCIe, MSI, and MSI-X fields are outside this chunk.
- Earlier chunks are needed to determine whether `VF27` is structurally identical to `VF28`-`VF30` from the start of its config-space block.
- The file-level include guard and opening generated-header context are outside this chunk; this range only contains the closing `#endif`.
- Register offsets, default values, access permissions, reset behavior, and runtime call sites are not present in this shift/mask-only range.
- Hardware semantics for vendor scratch registers, exact VSEC content, AER side effects, and PF1 indexed MMIO aperture behavior require the generated register database, PCIe specification context, or driver usage outside this chunk.

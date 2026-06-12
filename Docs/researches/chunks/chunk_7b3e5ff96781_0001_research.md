# Chunk Research: chunk_7b3e5ff96781_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`
Line range: 1-4614

## Scope and Role

This chunk is the first 4,614 lines of an AMDGPU generated BIF 5.0 shift/mask header. It contains the license banner, include guard, and 4,589 preprocessor constants. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The visible API is a register-bitfield macro surface. Each register field is normally exported as a pair:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers combine these constants with register-address macros from companion headers and with read/modify/write helper code elsewhere. The chunk covers BIF base registers, power and reset controls, doorbell and flush controls, GPU IOV and SR-IOV-related config fields, PCI/PCIe capability fields, internal PCIe wrapper/control/debug/performance fields, soft-reset controls, lane/PHY controls, and the beginning of PB0 PLL override/status fields.

## Visible APIs and Register-Map Surface

- Lines 24-26 establish the `BIF_5_0_SH_MASK_H` include guard. The matching `#endif` is outside this chunk at the end of the full header.
- Early BIF/MMIO access and configuration fields include `MM_INDEX`, `MM_INDEX_HI`, `MM_DATA`, `BIF_MM_INDACCESS_CNTL`, `BIF_DOORBELL_APER_EN`, `BUS_CNTL`, `CONFIG_CNTL`, `CONFIG_MEMSIZE`, aperture sizing, scratch registers, RLC interrupt controls, BME status, atomic error logging, reset enable fields, and config-register routing controls.
- Debug, credit, interrupt, and coherency fields include `HW_DEBUG`, `MASTER_CREDIT_CNTL`, `SLAVE_REQ_CREDIT_CNTL`, `BX_RESET_CNTL`, `INTERRUPT_CNTL`, `BIF_DEBUG_CNTL`, `BIF_DEBUG_MUX`, `BIF_DEBUG_OUT`, and HDP memory/register coherency flush controls.
- BIF doorbell, XDMA, peer, bus-number, hang-protection, and performance groups define fields for aperture enable/bounds, doorbell monitor/interrupt/loopback behavior, FB read/write enable, bus/devfn matching, pending transaction status, BIF performance counters, HDP flush request/done bits for CP0-CP9 and SDMA0-1, and per-slave hang errors.
- BACO and VDDGFX groups expose power-isolation and power-off control/status: `BACO_CNTL`, `BF_ANA_ISO_CNTL`, `MEM_TYPE_CNTL`, `BACO_CNTL_MISC`, `SMU_BIF_VDDGFX_PWR_STATUS`, `BIF_VDDGFX_GFX0` through `GFX5`, reserved VDDGFX regions, and `BIF_VDDGFX_FB_CMP`.
- SMU and doorbell global-aperture fields include `BIF_SMU_INDEX`, `BIF_SMU_DATA`, and `BIF_DOORBELL_GBLAPER1/2_*`.
- Garlic and HDP flush/remap fields cover `GARLIC_FLUSH_CNTL`, eight start/end address pairs, `GARLIC_FLUSH_REQ`, `GPU_GARLIC_FLUSH_REQ/DONE` for CP0-CP9 and SDMA0-3, and remapped HDP flush addresses.
- BIOS scratch, BIF ring-buffer, and mailbox fields cover `BIOS_SCRATCH_0` through `15`, `BIF_RB_CNTL`, base/read/write pointers, writeback address fields, four transmit and receive mailbox DWORDs, mailbox valid/ack controls, and mailbox interrupt enables.
- GPU IOV fields include virtual reset request, VM init status, reset notification, total/consumed framebuffer accounting, idle latency, and six MMIO map ranges in both `BIF_GPUIOV_*` and non-prefixed `BIF_*` forms.
- PCI config-space and capability fields begin with `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST/BAR/ROM/capability pointer fields, subsystem IDs, and interrupt line/pin. They continue through PMI, PCIe capability, device/link control and status, MSI/MSI-X, vendor-specific extended capabilities, VC, serial number, AER, BAR resizing, power budget, DPA, secondary PCIe, lane equalization, ACS, ATS, PRI, PASID, TPH, multicast, LTR, ARI, and SR-IOV capability/control fields.
- GPU IOV vendor-specific PCIe capability fields include GPUIOV VSEC headers, SR-IOV shadow, command control/status, reset notification, VM init/busy status, context metadata, total framebuffer accounting, per-VF framebuffer offset/size for VF0-VF15, GPU idle latency, MMIO map ranges, and scheduler registers.
- Internal PCIe wrapper/control/debug fields include indirect `PCIE_INDEX/DATA`, link-count controls, eFuse straps, wrapper scratch/misc/adapt controls, hardware debug bits, NAK counters, `PCIE_CNTL`, `PCIE_CONFIG_CNTL`, debug/interrupt status, RX/TX attributes, CI control, bus control, LC state/status snapshots, WPR reset controls, last TLP capture registers, I2C register bridge, PCIe P/PHY status/control, OBFF, TX LTR, idle status, and several performance-counter selector/result groups.
- Strap and PRBS groups include `PCIE_STRAP_F0`, `PCIE_STRAP_F1`, limited F2-F6 entries, MSI-X/misc/PI/I2C strap fields, PRBS clear/status/misc/user-pattern/bitcount/error-count registers, and F0 DPA capability/control/allocation fields.
- Reset and low-level PHY/control groups include `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, command/control banks `SWRST_COMMAND_0/1`, `SWRST_CONTROL_0` through `6`, endpoint reset command/control, `CPM_CONTROL`, `GSKT_CONTROL`, `LM_CONTROL`, lane TX/RX muxes, lane enable, PRBS lane control, lane power controls, PB0 global controls/status/overrides/straps, PB0 DFT controls/status, RO PLL controls/overrides/status, and LC0/LC1 PLL controls/overrides/status.

## Control Flow

There is no runtime control flow in this chunk. The implicit flow is compile-time field extraction and composition:

1. Driver code reads a 32-bit MMIO/config register or prepares a new register value.
2. Code masks a field with `<REGISTER>__<FIELD>_MASK`.
3. Code shifts values using `<REGISTER>__<FIELD>__SHIFT`.
4. Code writes the composed register value through AMDGPU register access helpers.

Several visible register families imply hardware sequencing, but the sequencing logic is outside this header. Examples include mailbox valid/ack handshakes, ring-buffer read/write pointers, HDP/garlic flush request/done polling, SWRST command/status transitions, endpoint FLR reset behavior, PCIe retrain/equalization fields, and power-isolation/BACO/VDDGFX enable and status fields.

## State and Data Model

- The software state exposed by this chunk is purely preprocessor state. All names expand to integer constants and are globally visible after inclusion.
- The represented runtime state is hardware register state: PCI config-space bits, memory-mapped BIF/PCIe control bits, power-management controls, reset controls, mailbox/ring-buffer state, flush request/done state, error status/mask/severity state, and PHY/PLL/debug state.
- Most values are 32-bit masks. Shifts range from zero to bit 31. Some fields occupy whole 32-bit registers; others define narrow single-bit enables/status flags or multi-bit encoded selectors.
- Repeated register families encode arrays by name rather than by typed data structure: BIOS scratch 0-15, peer offsets 0-3, VDDGFX ranges, garlic flush address windows 0-7, CP0-CP9/SDMA flush bits, PCIe lane equalization 0-15, VF framebuffer entries 0-15, PRBS error counters 0-15, and lane mux/power-control groups.
- Several groups intentionally mirror PCI/PCIe specification layouts. `COMMAND`, `STATUS`, MSI/MSI-X, AER, ACS, ATS, PASID, PRI, SR-IOV, LTR, ARI, VC, and link/device capability fields are register-field declarations, not policy code.

## Dependencies

- The header depends on consumers including it alongside address-definition headers such as the matching BIF 5.0 `*_d.h`/offset files. This chunk gives masks and shifts only; it does not define the MMIO register addresses used to access those fields.
- Known include users in this tree include SMU7-era BACO and SMU manager code such as `fiji_baco.c`, `polaris_baco.c`, `tonga_baco.c`, `smu7_baco.c`, and SMU manager headers/sources that include `bif/bif_5_0_sh_mask.h`.
- Generic AMDGPU register helpers, PCI config accessors, and power-management sequences are required to interpret these constants. This header does not provide locking, ordering, polling, or read-modify-write behavior.
- Hardware meaning depends on AMD BIF 5.0 register documentation or the generator database. The comments in this chunk identify the file as register documentation, but individual macros have no explanatory comments.
- Macros overlap names with other generated ASIC register headers. Correct include selection depends on the target ASIC/IP block generation; mixing BIF versions can silently compile while producing wrong bit operations if shared macro names have different values.

## Risks and Invariants

- This is generated hardware ABI data. Manual edits are high risk because call sites depend on exact spelling and exact numeric values.
- The pair naming convention is the main invariant. A missing `_MASK` or `__SHIFT`, or a spelling drift between the pair, can break consumers only when a particular field is compiled.
- Some field names include doubled suffixes such as `*_MASK_MASK` for fields whose logical name already ends in `MASK` (`BF_ANA_ISO_CNTL__BF_ANA_ISO_DIS_MASK_MASK`, `MSIX_MSG_CNTL__MSIX_FUNC_MASK_MASK`, `PCIE_PRBS_MISC__PRBS_CHK_ERR_MASK_MASK`). Tools must not assume a single `_MASK` suffix separates register field names from generated suffixes.
- Full-register masks such as `0xffffffff` should be treated as unsigned 32-bit values by consumers. Signed integer assumptions can cause warnings or bad comparisons on some compilers or static analysis paths.
- Control and status macros sit side by side without access-mode metadata. Write-one-to-clear, read-only, sticky, shadowed, and strap-derived fields cannot be identified from this chunk alone.
- Many groups represent reset, power gating, link training, and PLL override fields. Incorrect write sequencing can hang hardware, lose PCIe link, corrupt power-state transitions, or break virtualization isolation.
- Repeated families invite ad hoc code generation by string matching, but the naming is not perfectly uniform across groups. For example, GPUIOV fields use both `BIF_GPUIOV_*` MMIO names and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` config-space names for related concepts.
- The chunk ends at line 4614 after `PB0_PLL_LC1_SCI_STAT_OVRD_REG0`; the immediately following lines continue with `PB0_PLL_LC2_SCI_STAT_OVRD_REG0`. Any analysis of PB0 LC PLL status families is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- The include guard closes after this chunk, so the complete header structure requires later lines.
- `PB0_PLL_LC2_SCI_STAT_OVRD_REG0` and subsequent PB0/PIF/LC/PLL/register families continue in following chunks.
- This chunk defines masks and shifts only. Matching register address macros, base-index constants, and any generated default values must be resolved from companion BIF headers and other AMDGPU ASIC register directories.
- Runtime semantics for BACO, VDDGFX, doorbells, HDP/garlic flushes, mailbox/ring-buffer operations, SR-IOV/GPUIOV management, PCIe link control, SWRST, lane muxing, PRBS, and PLL overrides are in driver source files outside this header.
- Access width, reset values, read/write permissions, write-one-to-clear behavior, required delays, and polling timeouts are not visible in this chunk and must be supplied by hardware documentation or consuming code.

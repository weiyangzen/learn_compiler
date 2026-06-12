# Chunk Research: chunk_7cd50dd5a75b_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 115981-118433

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register field mask/shift header section. It contains preprocessor `#define` constants grouped by register comment markers and address-block comments. There are no functions, structs, enums, storage objects, inline helpers, conditional compilation branches, or executable statements in the requested range.

The visible range contains 2,139 `#define` lines. Most registers provide paired `__SHIFT` and `_MASK` macros for individual bit fields; wide status, mask, counter, scratch, aperture, remap, and reserved registers are represented as single full-width or sub-width masks. The chunk starts in the middle of `PCIE0PortBIntNonFatal_ACTION_CONTROL` and ends in the middle of `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC`.

## APIs And Data Defined

The exported API is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a named field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field before or after shifting.
- Register comment markers such as `//RCC_DEV0_3_RCC_BUS_CNTL` group the following macros by hardware register.
- Address-block comments indicate the NBIO sub-block that owns the subsequent register definitions.

Major visible groups:

- PCIE0 and NBIF1 RAS/action controls for port error classes: `Serr`, internal fatal/nonfatal/correctable, external fatal/nonfatal/correctable, and parity error action controls for ports B through F and NBIF1 ports A through C. Each action control exposes `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`.
- Sync flood, NMI, APML, and poison handling registers: `SYNCFLOOD_STATUS`, `NMI_STATUS`, `POISON_ACTION_CONTROL`, internal poison status/mask, egress poison low/high status and masks, egress poison severity, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- `nbio_iohub_nb_ioapiccfg_ioapic_cfgdec`: `FEATURES_ENABLE` bits for IOAPIC extension, sideband, secondary, processor mode, and INTx level-only behavior.
- `nbio_iohub_iommu_l2a_l2acfg`: IOMMU L2A performance counters, L2 status, L2 control registers, DTC/ITC/PTC cache/hash/way controls, credit/update-filter/error-rule controls, clock gating, page-size control, memory/power-gating controls, and ECO control.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` and `nbio_nbif0_bif_bx_SYSDEC`: BIF/BX MM index/data registers, PCIe index/data windows, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt controls, and GFX MMIO register CAM address/remap/control/completion registers.
- `nbio_nbif0_rcc_strap_BIFDEC1`: global BIF strap registers, DEV0 port strap registers, and DEV0 EPF0/EPF1 strap registers. These include PCIe generation enable/disable straps through Gen5, link reset, AP/SWUS, ECRC, ACS/AER/ARI, DLF, margining, alternate protocol, LTR, DPA, MSI/MSI-X, PASID, ATS, PRI, page request, TPH, power, aperture, subsystem IDs, function type, and link/power-management capabilities.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`: endpoint-facing DEV0 PCIe control/status macros, interrupt control/status, RX/TX controls, config decode hidden-register gates, LTR controls, DPA capability/control/substate allocation, PME control, requester ID, error handling, and link speed controls.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream port reserved/scratch/control macros, config control, RX control, bus control, hidden-register decode gates, strap miscellaneous fields, downstream error control, link speed/control fields, multifunction strap, and LTR message info.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: EPF0 RCC error log, doorbell aperture enable, config memsize/reserved, and IOV function identifier fields.
- `nbio_nbif0_rcc_dev0_BIFDEC1`: DEV0 RCC interrupt, BACO, reset, VDM support, margining parameters, GPUIOV/host VM/console IOV, peer register ranges, bus control, config aperture, XDMA bounds, and the start of feature-control miscellaneous fields.

## Control Flow

There is no runtime control flow in this chunk. The header does not perform MMIO reads/writes, polling, delays, locking, branching, or sequencing.

The only ordering is register-map order:

1. Continue PCIE0 port B action-control definitions from the previous chunk and proceed through PCIE0 ports C through F.
2. Define NBIF1 port A through C action-control fields using the same RAS action pattern.
3. Define global sync-flood, NMI, poison, egress poison, APML status/control/trigger fields.
4. Transition through address blocks for IOAPIC, IOMMU L2A, BIF/BX, RCC straps, endpoint PCIe, downstream PCIe, downstream port PCIe, EPF0 PF/VF, and DEV0 RCC controls.
5. End partway through `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC`, leaving the final field mask and following bus-number registers for the next chunk.

Any real programming sequence, read-modify-write policy, write-one-to-clear behavior, posted-write flush, reset ordering, or hardware timing rule must be supplied by consumers and hardware documentation outside this header.

## State And Data Effects

This chunk has no direct software or hardware side effects. It defines preprocessor constants only; it does not allocate memory, mutate software state, perform I/O, or emit code by itself.

The constants indirectly affect hardware state when included by AMDGPU/NBIO code that combines them with register offsets and MMIO helpers. The represented fields can control or observe:

- RAS action routing for fatal, nonfatal, correctable, SERR, parity, poison, APML, sync-flood, link-disable, and interrupt-generation paths.
- IOMMU L2A performance event selection/counters, cache behavior, exclusion handling, hash/way selection, page-size support, error-rule behavior, clock gating, memory power gating, and power-gate controls.
- BIF/BX indexed register windows, BIOS scratch communication fields, interrupt routing for RLC/VCE/UVD, and GFX MMIO CAM remap/enable/completion behavior.
- PCIe strap-derived capabilities and policy for link generation, link width, payload/read request sizes, reset, AER/ACS/ARI, ECRC, PASID/ATS/PRI/page request, DLF, margining, LTR, DPA, MSI/MSI-X, TPH, power management, alternate protocols, SWUS apertures, and endpoint/downstream behavior.
- SR-IOV and virtualization surfaces such as IOV function identifiers, GPUIOV regions, host VM enable, console IOV mode, VF offsets/strides, peer register ranges, and doorbell aperture enable.
- RCC device controls for BACO request suppression, reset enable, VDM support, bus permissions, poisoned completion logging, XDMA aperture bounds, and miscellaneous feature controls.

Incorrect masks or shifts usually compile cleanly but can direct consumers to the wrong bit. Likely failure modes include misrouted RAS events, disabled or overactive sync flood/APML signaling, broken PCIe link capability advertisement, bad power-management straps, incorrect IOMMU cache behavior, failed SR-IOV/doorbell setup, or writes to reserved/control bits with device-wide side effects.

## Dependencies

Visible and inferred dependencies:

- This header supplies field masks and shifts only. Corresponding NBIO register offsets, base addresses, and instance definitions are expected in adjacent generated NBIO offset/header files, not in this line range.
- Consumers are expected to pair these macros with AMDGPU register access helpers and standard read-modify-write helpers so masks are applied before shifting values into register words.
- The naming and address-block layout imply generation from an AMD hardware register database. This chunk does not define reset values, legal encodings, access permissions, sticky semantics, write-one-to-clear rules, reserved-bit requirements, or side-effect timing.
- RAS/APML/poison definitions depend on adjacent chunks for preceding PCIE0 port A and the first part of PCIE0 port B action-control coverage.
- The DEV0 RCC feature-control miscellaneous register depends on the following chunk for its final visible field mask and subsequent DEV0 bus-number/control definitions.
- Many strap fields mirror PCIe specification concepts, but this header only exposes bit layout; policy decisions about enabling AER, ACS, PASID, ATS, PRI, DPA, LTR, TPH, and power states are external.

## Risks And Invariants

- Boundary risk: line 115981 begins after the `PCIE0PortBIntNonFatal_ACTION_CONTROL` register marker and after its first two shift macros. The complete register group begins before this chunk.
- Boundary risk: line 118433 ends before `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC__HOST_POISON_FLAG_CHECK_FOR_CHAIN_DIS_MASK`, so the visible register group is incomplete.
- The repeated action-control pattern uses identical masks and shifts across many ports and error classes. Copy/paste or generated-name mistakes are hard to detect at compile time because all macros are valid integer constants.
- `IntrGenSel` and similar multi-bit fields require caller-side range checks before shifting; the macros do not enforce legal encoded values.
- Fields named `RESERVED`, `*_RESERVED`, or full-width reserved/config registers should be preserved unless hardware documentation explicitly allows writes. This chunk cannot identify safe write values.
- Strap fields often describe hardware configuration sampled from fuses, ROM straps, or pins. Treating them as normal mutable runtime policy bits may not be valid for all registers or platforms.
- Error status and timer-expired fields may be sticky, clear-on-write, or read-only depending on hardware semantics not visible here. Full-register writes using these masks can accidentally clear or set unrelated status bits if consumers do not preserve/clear correctly.
- Low masks such as `0xFFL`, `0x1FL`, and `0x0100L` are used for some DPA/PME fields instead of consistently padded 32-bit constants. Consumers should rely on numeric value, not textual width.
- Several blocks distinguish endpoint, downstream, downstream-port, PF/VF, EPF0, and EPF1 naming. The similar register names increase the risk of using a macro for the wrong PCIe function or port context.

## Unresolved Cross-Chunk References

- The beginning of `PCIE0PortBIntNonFatal_ACTION_CONTROL`, including its register marker and `APML_ERR_En`/`IntrGenSel` shift definitions, is before line 115981.
- Earlier PCIE0 action-control coverage for port A, `PCIE0PortBIntFatal_ACTION_CONTROL`, and preceding NBIO RAS registers is outside this chunk.
- `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC__HOST_POISON_FLAG_CHECK_FOR_CHAIN_DIS_MASK` and the following `RCC_DEV0_2_RCC_BUSNUM_*` registers continue after line 118433.
- Register offsets, include guards, generation metadata, base-address selection, reset values, legal field encodings, access permissions, and MMIO access helpers are not visible in this requested range.
- Cross-file consumers that use these macros to program NBIO, PCIe, IOMMU, RAS, SR-IOV, BACO, XDMA, or APML behavior are outside this chunk and must be inspected separately to determine runtime behavior.

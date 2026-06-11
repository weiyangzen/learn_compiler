## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield header. It defines C preprocessor macros for register field shifts and masks, intended to be paired with register address headers and used by AMD DRM driver code for MMIO/config-space programming. The visible content is entirely declarative: no functions, structs, includes, or executable logic.

Important symbol groups visible:

- `BIF_CFG_DEV1_EPF0_LANE_{4..15}_MARGINING_LANE_{CNTL,STATUS}`: repeated PCIe lane margining fields for receiver number, margin type, usage model, and payload. All lanes use the same bit layout: receiver bits `0:2`, margin type `3:5`, usage model bit `6`, payload bits `8:15`.
- `BIF_CFG_DEV1_EPF0_PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, `RTR_DATA2`: PCIe enhanced capability and reset-time reporting fields.
- `NB_NBCFG0_*`: northbridge PCI configuration fields such as vendor/device ID, command/status bits, class/header info, subsystem IDs, scratch registers, PCI arbitration, DRAM base, and indexed-data mutex registers.
- `FASTREG_*`, `PSP_BASE_ADDR_*`, `SMU_BASE_ADDR_*`, `MISC*_BASE_ADDR_*`: aperture/base-address enable, lock, and address fields for firmware/control blocks.
- `NB_*`, `SW_*`, `APML_*`, `MCA_*`: miscellaneous NB control, bus numbering, MMIO/DRAM top/base, software interrupt/NMI/SMI/SCI controls, APML status/control, and MCA SMN interrupt routing.
- `CAM_*` and `TRAP_*`: CAM targeting and trap request/response definitions, including 16 repeated trap control/address/command/mask blocks.
- `PARITY_*`, `RAS_*`, `SYNCFLOOD_*`, `INTERNAL_POISON_*`, `EGRESS_POISON_*`: RAS/parity/error severity, poison status/mask, sync flood, NMI, and APML error reporting fields.
- `PSP_INTERNAL_POISON_*`, `PSP_EGRESS_POISON_*`: PSP-specific poison status bitmaps.
- `NB_PCIE0RCBDG_INDCFG{0..2}_RC_SMN_{INDEX,DATA}`: indirect SMN index/data access registers.
- `L2_*`: IOMMU L2A performance counters, cache/TLB controls, hash/way controls, credit controls, page-size control, memory power gating, and ECO register fields.
- `FEATURES_ENABLE`: IOAPIC feature toggles.
- `PCIE_USB4_*` and `BIF_BIF256_CI256_RC3X4_USB4_*`: PCIe/USB4 adapter-layer, TX/RX, reset, clock/power gating, and master-control bitfields.
- The chunk ends mid-definition at `BIF_CFG_DEV0_RC0_CO`, so the `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` block is incomplete in this view.

Dependencies are implicit: consumers need the matching register-address definitions and standard AMD bitfield helper conventions that combine `*_SHIFT` and `*_MASK`. The macros themselves have no type safety and use `L`-suffixed integer constants, generally assuming 32-bit register fields.

Integration role: this header is hardware ABI documentation encoded as macros. Driver code can construct field values, mask register reads, and update hardware registers without hard-coded bit numbers. Since it targets `nbio_7_11_0`, it is ASIC-version-specific and should not be treated as a generic NBIO layout.

Risks and study notes:

- The file appears generated; manual edits are high risk because many blocks are mechanically repetitive and one wrong mask/shift silently misprograms hardware.
- Repeated numbered blocks, especially lane, trap, stall, poison, and L2 cache controls, are good candidates for script-based validation against source register specs.
- Some fields are write-sensitive by name, such as locks, unlock bits, soft invalidates, error injection triggers, and interrupt/sync-flood controls.
- The partial chunk begins and ends inside larger macro sequences, so surrounding context is required before making completeness or include-guard judgments.

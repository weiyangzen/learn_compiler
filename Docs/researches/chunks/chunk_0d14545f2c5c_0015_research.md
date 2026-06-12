# Chunk Research: chunk_0d14545f2c5c_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 34417-36877

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header region. It contains preprocessor constants only: each register field is exposed as a `#define` pair or set of pairs using the naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no C functions, structs, enums, storage definitions, or runtime branches in this slice. The effective API is the macro namespace consumed by AMDGPU/NBIO register access helpers elsewhere.

## Register API Surface

The slice starts in the middle of `BIF_CFG_DEV1_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`, then completes the tail of the `BIF_CFG_DEV1_RC0` PCIe extended-capability block:

- 8 GT/s per-lane equalization control for lanes 6-15, with downstream/upstream TX preset and RX preset hint fields.
- ACS extended capability/list, ACS capability, and ACS control fields for source validation, translation blocking, P2P redirect, upstream forwarding, egress control, and direct translated P2P.
- Data Link Feature capability/status fields, including local/remote DLF-supported bitsets and DLF exchange/valid bits.
- 16 GT/s PHY capability list, reserved link cap/control, link status, parity mismatch status, per-lane 16 GT/s equalization presets, and PCIe margining cap/status/control/status fields for lanes 0-15.

The main body of the chunk defines the full `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp` address block for `BIF_CFG_DEV2_RC0`. It mirrors PCI/PCIe root-complex configuration-space layout:

- Conventional PCI identity/configuration: vendor/device ID, command/status, class/revision/interface, cache/latency/header/BIST, BARs, bridge bus numbers, IO/memory/prefetch windows, ROM base, interrupt line/pin, bridge control, and extended bridge control.
- Power-management capability and status/control fields.
- PCIe capability registers: device/link/slot/root capabilities, controls, and statuses, including link speed/width, ASPM, common clock, retrain, bandwidth notification, slot power/attention/presence, PME, error reporting, FLR, atomic ops, LTR/OBFF, 10-bit tags, end-to-end TLP prefixes, and emergency power reduction.
- MSI and SSID capabilities, MSI address/data registers, MSI map capability, and vendor-specific PCIe capability fields.
- Virtual Channel capability/control/status for port VC, VC0, and VC1 resources.
- Device serial number and Advanced Error Reporting capability fields, including uncorrectable status/mask/severity, correctable status/mask, AER capability/control, header log, root error command/status, error source ID, and TLP prefix logs.
- Secondary PCIe capability, Link Control 3, lane error status, 8 GT/s lane equalization controls for lanes 0-15, ACS/DLF/16 GT/s capabilities, 16 GT/s per-lane equalization, and PCIe margining controls/status for lanes 0-15.

The next address blocks expose BIF bridge/index and system registers:

- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF1 MM index/data/index-high fields, including index and write-enable bits.
- `nbio_nbif0_bif_bx_SYSDEC`: PCIE indirect index/data pairs, SBIOS scratch registers 0-3, BIOS scratch registers 0-15, RLC/VCE/UVD interrupt-control bits, and graphics MMIO register CAM address/remap/control/completion registers.

The chunk ends in the beginning of `nbio_nbif0_rcc_strap_BIFDEC1:1`:

- Complete `RCC_STRAP1_RCC_BIF_STRAP0` masks for strap pins and BIF behavior such as Gen3/Gen4 disable, VGA disable, BIOS ROM enable, PX capability, MSI payload behavior, error ignore controls, P2P passing, bus-number checking, big APU mode, and link-down reset.
- Partial `RCC_STRAP1_RCC_BIF_STRAP1` definitions through `STRAP_BIF_SLOT_POWER_SUPPORT_EN_MASK` at the chunk boundary.

## Control Flow

There is no executable control flow in this chunk. Consumers include this header and use the macros to construct read/modify/write masks against memory-mapped or config-space register addresses defined in companion `*_offset.h` headers. The only ordering visible here is generated register order by address block and register name.

Repeated per-lane groups are mechanically structured. For 8 GT/s equalization, each lane uses the same field layout: downstream TX preset at shift `0x0`, downstream RX preset hint at `0x4`, upstream TX preset at `0x8`, and upstream RX preset hint at `0xc`. For 16 GT/s equalization, each lane uses downstream-port and upstream-port TX preset nibbles. For margining, each lane has paired control/status registers with receiver number, margin type, usage model, and margin payload fields.

## State and Data Semantics

This file defines symbolic access to hardware state; it does not own that state. Important state classes visible in the chunk are:

- PCI/PCIe configuration state for DEV2 root-complex function 0, including bus numbering, bridge apertures, command bits, MSI routing, and capability-list links.
- Link training/equalization state for 8 GT/s and 16 GT/s operation, including link status, equalization phases, parity mismatch status, and per-lane preset controls.
- Error state and policy for PCIe AER, including correctable/uncorrectable status, masks, severity, root error command/status, and captured header/TLP-prefix logs.
- ACS, VC, DLF, and margining capability/control/status state.
- BIOS/SBIOS scratch state and indirect register access selectors/data registers.
- Interrupt state/control bits for RLC, VCE, and UVD command completion, hang recovery, FLR-needed conditions, VM-busy transitions, and UVD instance selection.
- Graphics MMIO register CAM mapping state through CAM address, remap address, enable, and completion-value masks.
- Strap-derived hardware configuration state in RCC strap registers.

Most masks are 8-, 16-, or 32-bit register subfields represented with `L`-suffixed integer constants. Several fields are full-width `0xFFFFFFFFL` pass-through masks for scratch, BAR, log, or reserved registers.

## Dependencies

The macros depend on the C preprocessor and on downstream code using matching register offsets and accessors. Their practical dependencies are:

- Companion generated NBIO address/offset headers for actual register addresses.
- AMDGPU/NBIO code that applies these masks with register read/write helpers.
- PCIe architectural semantics for capability, AER, ACS, VC, DLF, 8 GT/s/16 GT/s equalization, and lane margining fields.
- Hardware generation consistency: these constants are specific to `nbio_7_7_0` and should not be mixed with other ASIC register tables.

This chunk introduces no include dependencies and has no local compile-time guards of its own.

## Risks and Review Notes

- Because this is generated hardware ABI data, manual edits are high risk. A wrong shift or mask can silently program the wrong hardware field.
- The chunk begins and ends mid-register-family. `BIF_CFG_DEV1_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` is incomplete at the start, and `RCC_STRAP1_RCC_BIF_STRAP1` is incomplete at the end. Any merged analysis must stitch those groups to adjacent chunks.
- DEV1 and DEV2 contain many repeated lane fields. Copy/paste or generator drift would be hard to spot by inspection; validation should compare against the authoritative register database, not only local pattern matching.
- Fields named `*_MASK_MASK`, especially in AER mask registers, are mechanically correct under the generator naming convention but visually easy to confuse with duplicated suffix errors.
- Some registers are declared `RESERVED` with full-width masks. Downstream code should not infer writable behavior from the presence of a mask alone.
- Strap fields describe reset/fuse/ROM-derived configuration and may be read-only or timing-sensitive depending on hardware. The header does not encode access permissions.

## Unresolved Cross-Chunk References

- Lines before 34417 contain the earlier DEV1 PCIe configuration and the start of `BIF_CFG_DEV1_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`; this chunk only includes the final three mask defines for lane 5 and then lanes 6-15.
- Lines after 36877 continue `RCC_STRAP1_RCC_BIF_STRAP1` and later strap registers; the complete strap1 mask set is not visible here.
- Register offsets, access permissions, reset values, and semantic enumerations are not present in this `*_sh_mask.h` chunk and must be resolved from companion generated headers or AMD register specifications.
- Runtime users of these macros are not visible in this slice; usage patterns such as whether fields are read-only, write-one-to-clear, latched, or protected require cross-reference into AMDGPU NBIO/PCIe code and hardware documentation.

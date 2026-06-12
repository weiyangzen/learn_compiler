# Chunk Research: chunk_5f991d99b51c_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 22142-24697

## Scope And Purpose

This chunk is part of a generated AMD NBIO 7.11.0 register shift/mask header. It exports C preprocessor constants only: every API surface in this range is a `#define` naming one hardware register field's bit shift or bit mask. There are no functions, types, storage objects, inline helpers, includes, or executable statements.

The chunk spans multiple hardware address blocks and register families:

- The tail of `BIF_CFG_DEV1_EPF0` PCIe lane margining definitions for lanes 4-15, plus PCIe RTR enhanced capability data.
- `nbio_iohub_nb_nbcfg_nb_cfgdec` northbridge configuration registers.
- `nbio_iohub_nb_fastreg_fastreg_cfgdec` fast-register aperture fields.
- `nbio_iohub_nb_misc_misc_cfgdec` miscellaneous NBIO, memory aperture, trap, software interrupt, CAM, VDM, xbar stall, MMIO base, southbridge, USB QoS, and MCA SMN interrupt fields.
- `nbio_iohub_nb_rascfg_ras_cfgdec` RAS, parity, sync-flood, NMI, poison, and APML fields.
- `nbio_iohub_nb_psprascfg_pspras_cfgdec` PSP poison status fields.
- Devind and PCIE RC bridge indirect SMN index/data fields.
- `nbio_iohub_iommu_l2a_l2acfg` IOMMU L2A performance, cache, credit, page-size, error-rule, and memory power-gating fields.
- IOAPIC feature enable fields.
- `nbio_pcie0_pciedir` PCIe-over-USB4/TPI/TXAL/RXAL/AL control fields.
- The beginning of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, ending mid-register after the first `BIF_CFG_DEV0_RC0_COMMAND` mask.

## Exported Macro API

The naming convention is consistent with the rest of this generated header:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's starting bit index.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted register mask.
- Some one-bit or legacy-generated fields export only a `_MASK` macro in this slice, for example several `BIF_BIF256_CI256_RC3X4_USB4_*` power/control fields.

Notable exported groups include:

- `BIF_CFG_DEV1_EPF0_LANE_N_MARGINING_LANE_CNTL` and `..._STATUS` fields for receiver number, margin type, usage model, and payload. The visible range starts in lane 4's control register because the previous chunk contains the first part of lane 4 and earlier lanes.
- `NB_NBCFG0_*` fields for PCI-like vendor/device IDs, command/status, class/header, adapter IDs, scratch registers, PCI control, arbitration, DRAM slot base, and index-data mutexes.
- `NB_*`, `SW_*`, `APML_SW_STATUS`, `SW_GIC_SPI_CNTL`, `SW_SYNCFLOOD_CNTL`, `CAM_*`, and `PCIE_VDM_*` fields for NBIO control, DRAM address windows, software interrupt status, sync flood signaling, CAM match configuration, and vendor-defined message steering.
- `STALL_CONTROL_XBARPORT0..5_0/_1` fields for per-virtual-channel request and response stall enables.
- `PSP_BASE_ADDR_*`, `SMU_BASE_ADDR_*`, `FASTREG*_BASE_ADDR_*`, and `MISC0..3_BASE_ADDR_*` fields for MMIO enable, lock, and base-address programming.
- `TRAP_STATUS`, `TRAP_REQUEST*`, `TRAP_RESPONSE*`, and `TRAP0..15_*` fields for trap request capture, response data, and 16 programmable trap comparators with address/command masks.
- `SB_*` fields for downstream bridge command, bus, IO/memory/prefetch windows, IRQ bridge controls, power management, slot capability, root control, ARI forwarding, and USB QoS.
- `MCA_SMN_INT_*` fields for SMN interrupt request address, MCM address, aperture ID, and cross-trigger.
- `PARITY_*`, `MISC_*_RAS_*`, `SYNCFLOOD_STATUS`, `NMI_STATUS`, `INTERNAL_POISON_*`, `EGRESS_POISON_*`, and `APML_*` fields for RAS severity, masking, interrupt routing, poison reporting, and APML-triggered NMI/sync-flood behavior.
- `PSP_INTERNAL_POISON_STATUS` and `PSP_EGRESS_POISON_STATUS_LO/HI` fields mirroring poison-status bitmaps for the PSP RAS block.
- `NB_INTSBDEVINDCFG0_*` and `NB_PCIE0RCBDG_INDCFG{0,1,2}_*` fields for indirect SMN index/data access.
- `L2_*` and `L2A_*` fields for IOMMU L2A performance counters, cache invalidation/bypass/parity/way controls, credit controls, page-size controls, error-rule disables, and memory power-gating thresholds.
- `FEATURES_ENABLE` IOAPIC feature bits.
- `PCIE_USB4_*` and `BIF_BIF256_CI256_RC3X4_USB4_*` fields for USB4 PCIe tunnel adapter behavior: TX/RX AL flushing, TPI reset handshakes, path enable checks, power gating, AL idle gating, hysteresis, error recording, clock gating, memory light sleep, max payload/read-request size overrides, tag overrides, and sync-flood dropping.
- The chunk begins `BIF_CFG_DEV0_RC0_VENDOR_ID`, `DEVICE_ID`, and `COMMAND`; the `COMMAND` masks continue in the next chunk.

## Control Flow And Data Flow

There is no runtime control flow in this chunk. Inclusion of this header only expands constants at compile time. Driver code elsewhere controls hardware by combining these masks and shifts with register access helpers, typically by reading a 32-bit register, clearing a mask, inserting a shifted value, and writing it back.

The implicit data flow is from silicon register descriptions into generated macros, then into AMDGPU/NBIO/PCIe/IOMMU/PSP/RAS code that manipulates MMIO, SMN, or PCI configuration registers. The constants in this chunk do not validate values or enforce field widths; callers must mask/shift correctly and know each register's access semantics.

## State And Side Effects

This header stores no software state. The represented hardware fields, however, correspond to stateful device controls and status latches:

- PCIe lane margining control/status fields reflect per-lane margining requests and results.
- NBIO command/status, DRAM aperture, MMIO base, and bridge fields affect address routing, enumeration, memory decode, and bus mastering.
- Trap, CAM, VDM, stall, and QoS fields affect fabric request observation, filtering, stalling, and routing.
- RAS, parity, sync flood, NMI, APML, and poison fields affect error classification, masking, severity, and interrupt/flood propagation.
- IOMMU L2A fields can invalidate or bypass translation caches, alter parity behavior, change page-size handling, and gate memory arrays.
- USB4 PCIe tunnel fields alter reset, idle, path enable, error handling, and clock/power behavior.

Because only masks/shifts are defined here, actual side effects occur only when external code writes registers using these macros.

## Dependencies And Integration

This chunk depends on the surrounding header for include guards, register address definitions, earlier lane/register fields, and subsequent fields for registers truncated by chunk boundaries. It is intended to be included by AMDGPU driver code and generated register-access wrappers that need ASIC-specific NBIO bit layouts.

Important integration assumptions visible here:

- Register names must match companion offset headers for NBIO 7.11.0. A mask/shift macro is useful only when paired with the correct register offset from adjacent generated files.
- The repeated field families rely on exact spelling. There are generated mixed-case and legacy spellings such as `USB_QoS_CNTL`, `SBlocated_Port`, `DTCLRUUpdatePri`, and `PTCAStoreFinalATSeperate`; downstream code must use the generated names exactly.
- Full-width masks use `0xFFFFFFFFL`, and many upper-bit masks use the signed C `long` suffix form. This is normal for AMD generated headers but can interact poorly with non-32-bit assumptions if callers do not use unsigned register types.
- Multiword register concepts are split into LO/HI macros, for example base addresses, trap addresses, egress poison bitmaps, and PSP egress poison bitmaps. Callers must coordinate both words.

## Risks And Edge Cases

- The chunk starts in the middle of lane 4 margining control definitions and ends in the middle of `BIF_CFG_DEV0_RC0_COMMAND`. Any per-file synthesis must merge adjacent chunks to avoid treating these as incomplete standalone APIs.
- There is no type safety or width checking. Incorrect caller values can bleed into adjacent bits unless callers mask before shifting.
- RAS, poison, sync-flood, NMI, APML, trap, CAM, and USB4 reset/power bits are high-impact hardware controls. Misapplied masks or stale generated values could affect error containment, interrupt delivery, PCIe tunneling stability, or low-power transitions.
- Several repeated groups are easy to copy/paste incorrectly in handwritten users. The generated macros are consistent in the visible chunk, but consumers that derive names programmatically need to handle register families with omitted lane numbers, mixed case, or suffix-only variations.
- Some registers appear to encode write-one-clear, lock, trigger, or status semantics by name, such as `NB_SPARE2_RW1C_*`, `*_LOCK`, `TrapRspTrigger`, `ParityErrGenTrigger`, and `APML_NMI_TRIGGER`. The macros do not convey safe write sequences.
- Full-width status and mask macros can tempt callers to overwrite reserved fields if they use them as write masks without consulting the register specification.

## Unresolved Cross-Chunk References

- Previous chunk: contains the include/header prologue, earlier address blocks, PCIe lane margining definitions for lanes 0-3, and the first part of lane 4 control before line 22142.
- Next chunk: continues `BIF_CFG_DEV0_RC0_COMMAND` masks after line 24697 and likely the rest of the `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` root-complex configuration block.
- Companion offset/address headers are required to map these shift/mask names to physical register addresses.
- Runtime semantics for triggers, locks, write-one-clear fields, poison status clearing, trap programming order, and USB4/TPI reset sequencing are not defined in this mask header and must be resolved from driver call sites or hardware documentation.

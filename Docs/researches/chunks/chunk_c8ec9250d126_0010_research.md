# Chunk Research: chunk_c8ec9250d126_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 22711-25144

## Scope

This chunk is a generated AMD NBIO 7.9.0 register bitfield mask header slice. It contains C preprocessor constants only: `#define` entries for bit shifts and pre-shifted masks, plus `//REGISTER_NAME` and `// addressBlock:` separator comments. There are no C functions, structs, enums, variables, or executable statements in this range.

The public macro convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit.
- `<REGISTER>__<FIELD>_MASK` gives the field's in-register bit mask.

The chunk contains 2,170 `#define` entries and 262 comment/separator lines. It starts in the middle of `NB_SPARE2` and ends in the middle of `PARITY_ERROR_STATUS_UNCORR_GRP14`, so both boundaries are incomplete.

## API Surface

Major register groups visible in this chunk:

- NB miscellaneous/configuration fields: tail of `NB_SPARE2`, `NB_REVID`, `NBIO_LCLK_DS_MASK`, `NB_BUS_NUM_CNTL`, MMIO base/limit, DRAM2 top/base, DRAM3 top/base, southbridge/upstream-switch location, and programmable PBr device/function remap registers.
- Software interrupt/status controls: `SW_NMI_CNTL`, `SW_SMI_CNTL`, `SW_SCI_CNTL`, `APML_SW_STATUS`, `SW_GIC_SPI_CNTL`, and `SW_SYNCFLOOD_CNTL`.
- CAM/debug targeting registers: `CAM_CONTROL`, target index/data address ranges, data payloads, and masks.
- Dropped DMA logging: `P_DMA_DROPPED_LOG_LOWER/UPPER` and `NP_DMA_DROPPED_LOG_LOWER/UPPER`, each exposing 32 one-bit log fields.
- PCIe VDM and crossbar throttling: `PCIE_VDM_NODE0_CTRL4`, `PCIE_VDM_CNTL2`, `PCIE_VDM_CNTL3`, and `STALL_CONTROL_XBARPORT0_0` through `STALL_CONTROL_XBARPORT5_1`.
- PSP/SMU aperture and scratch/control registers: `PSP_BASE_ADDR_LO/HI`, `SMU_BASE_ADDR_LO/HI`, `SCRATCH_4`, `SCRATCH_5`, `SMU_BLOCK_CPU`, and `SMU_BLOCK_CPU_STATUS`.
- Trap request/response registers: `TRAP_STATUS`, request address/command/attribute/data registers, response control/status/data registers, and `TRAP0` through `TRAP15` match/control/address/command/mask sets.
- PCI bridge-style configuration fields: `SB_COMMAND`, bus number/latency, IO/memory/prefetchable windows, IRQ/bridge controls, slot/root/device controls.
- MCA SMN interrupt routing: `MCA_SMN_INT_REQ_ADDR`, `MCA_SMN_INT_MCM_ADDR`, `MCA_SMN_INT_APERTUREID`, and `MCA_SMN_INT_CONTROL`.
- RAS parity configuration/status block beginning at `aid_nbio_iohub_nb_rascfg_ras_cfgdec`: parity thresholds, error injection controls, severity controls for uncorrected/corrected/UCP parity groups, global RAS status, and uncorrected parity error status groups 0-7 and 10-14.

Common field layouts:

- Full-width 32-bit payload or status registers use `0xFFFFFFFFL` masks, such as MMIO base/limit, scratch registers, trap request/response data, and dropped-DMA log halves.
- Per-bit status/log fields use sequential shifts `0x0` through `0x1f` with masks `0x00000001L` through `0x80000000L`, as seen in DMA dropped logs and parity error status groups.
- Address split fields use low/high register pairs and alignment-aware masks, for example trap low addresses begin at shift `0x2` with mask `0xFFFFFFFCL`, while high address portions are full-width.
- Aperture/base fields often reserve low address bits for enable/lock state and place address bits at shift `0x14` with masks such as `0xFFF00000L`.
- Severity controls pack 2-bit fields per group across a 32-bit word; uncorrected and corrected severity controls cover groups 0-15, while the visible UCP control covers groups 0-12 in this chunk.

## Control Flow

There is no runtime control flow in this header slice. Its behavior is compile-time macro substitution by downstream register helpers.

The intended use pattern is:

1. NBIO 7.9 driver code includes `nbio_7_9_0_offset.h` for register addresses and this `nbio_7_9_0_sh_mask.h` file for field layouts.
2. Consumers use helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15*`, and `RREG32_SOC15*` to pack, write, read, or decode hardware register values.
3. Runtime ordering, polling, locking, interrupt registration, and hardware sequencing are implemented in C consumers, not in this macro header.

The two visible C include users are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`. The sampled NBIO C file uses the generated offset/mask family for NBIO register programming, while the RAS manager file currently registers NBIO RAS interrupt sources with dummy set/process callbacks rather than directly walking the parity status macros from this chunk.

## State Model

This chunk owns no software state. It describes hardware-backed NBIO state that other code may access:

- NB identity/addressing state: revision ID, bus/segment number, MMIO apertures, DRAM top/base boundaries, and bridge window configuration.
- Interrupt/status state: software NMI/SMI/SCI status, APML status, GIC SPI vector routing, sync flood controls, and RAS/global status bits.
- Fabric/debug state: CAM matching, cross-trigger selection, dropped DMA log bits, PCIe VDM routing/master configuration, and per-port VC stall request/response controls.
- PSP/SMU access state: base addresses, enable/lock bits, SMU CPU blocking, and related status.
- Trap fabric state: current trap request validity/numbering, captured request metadata and data, response metadata/data, and 16 programmable trap comparators with enable, SMU interrupt, stage-2 pointer, cross-trigger, address, command, and mask fields.
- RAS parity state: correction/UCP thresholds, injection selector/trigger permissions, severity policy, global parity/error indicators, and per-group uncorrected parity-detected bitmaps.

Actual state mutation occurs through MMIO/SMN register writes in consumers. The macros only preserve symbolic names and bit positions.

## Dependencies

Direct dependencies are limited to the C preprocessor and downstream code that expects the exact generated macro names. The masks in this chunk must be paired with register address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; examples include matching offsets for `regPCIE_VDM_NODE0_CTRL4`, `regSTALL_CONTROL_XBARPORT0_0`, `regTRAP_REQUEST0`, and `regPARITY_ERROR_STATUS_UNCORR_GRP0`.

Runtime consumers depend on AMDGPU register-access infrastructure and helper macros from the broader driver, including SOC15 register read/write helpers and field packing/unpacking helpers. The generated macro values also implicitly depend on the AMD register database/generator that produced this NBIO 7.9.0 header.

Sibling NBIO generated headers, especially `nbio_7_11_0_sh_mask.h`, show similar register families with ASIC-specific differences. Whole-file analysis should not assume all NBIO 7.x variants have identical fields; for example, `PCIE_VDM_CNTL2` and trap control fields differ between visible NBIO versions.

## Risks

- Boundary incompleteness: line 22711 starts after the `NB_SPARE2` register comment and after `NB_SPARE2_RW1C_0` through `_13` shift definitions; line 25144 stops before the remaining `PARITY_ERROR_STATUS_UNCORR_GRP14` shift definitions and all of that register's mask definitions.
- High-bit signedness risk: masks use an `L` suffix, including high-bit and all-bit values such as `0x80000000L`, `0xC0000000L`, `0xFF800000L`, `0xFFFFFFFCL`, and `0xFFFFFFFFL`. Consumers should operate on unsigned 32-bit register values to avoid sign-extension or signed comparison surprises.
- Repetition drift risk: many generated patterns repeat across log bits, trap instances 0-15, stall-control ports, and parity groups. A single generator error or manual edit could silently misalign one field while nearby instances look correct.
- Hardware sequencing risk: enable/lock fields for PSP/SMU base apertures, trap trigger/control fields, parity injection triggers, and bridge aperture controls can have ordering or privilege requirements that are not visible in this header.
- Address/alignment risk: trap and aperture address fields intentionally omit low bits. Consumers must pre-align addresses before packing; the macros do not validate alignment.
- RAS policy risk: parity severity, injection, and global status masks expose low-level error handling controls. Incorrect writes could alter interrupt/fatal/nonfatal behavior or inject errors unexpectedly.
- ASIC-variant risk: similarly named NBIO registers in other generated headers may have different fields or base indices. Cross-version reuse of numeric masks without including the matching 7.9.0 header would be unsafe.

## Unresolved Cross-Chunk References

- Previous chunk must provide the beginning of `NB_SPARE2`, including the register separator and `NB_SPARE2_RW1C_0` through `NB_SPARE2_RW1C_13` shift definitions.
- Next chunk must provide the rest of `PARITY_ERROR_STATUS_UNCORR_GRP14`, including shifts for IDs 14-31 and masks for IDs 0-31, then subsequent parity status groups.
- Whole-file analysis should correlate this mask slice with `nbio_7_9_0_offset.h` and any default/SMN headers for reset values, register base indices, and address spaces.
- Runtime meaning of trap fields, VDM routing, crossbar stall encodings, parity group IDs, and legal severity values must be resolved from AMD hardware documentation or C consumers outside this macro-only chunk.

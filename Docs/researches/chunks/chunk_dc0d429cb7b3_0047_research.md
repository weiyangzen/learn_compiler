# Chunk Research: chunk_dc0d429cb7b3_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 111163-113633

## Scope

This chunk is a generated C preprocessor register-field header slice for NBIO 7.7.0. It contains only `#define` macros for bit shifts and masks plus generated register/address-block comments. There are no functions, structs, enums, includes, branches, loops, or executable statements.

The range starts in the tail of `BIF1_PCIE_LC_STATUS1`, then covers a large BIF1 PCIe/NBIO field-mask section: link control/status, WPR reset enables, RX/TX last-TLP capture, I2C debug access, configuration decode gates, clock request mapping, PHY/link-layer controls, SDP attributes, performance counters, straps, PRBS diagnostics, software reset controls, clock/power management, RX margining, transmit tracking/status, HIP apertures, and SMU-fenced controls. It then transitions into `nbio_iohub_nb_*` address blocks for scratch/fastreg/misc registers, memory and device mapping, VDM controls, crossbar stall controls, SMU/FASTREG MMIO base registers, trap request/response state, and trap comparators. The chunk ends at `TRAP5_ADDRESS_HI` and does not include that register's mask macro.

## APIs And Exports

- The public surface is a set of preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers include this header and use these constants to compose, extract, or test bitfields in 32-bit hardware registers.
- `BIF1_PCIE_LC_STATUS2`, `BIF1_PCIE_WPR_CNTL`, `BIF1_PCIE_CFG_CNTL`, `BIF1_PCIE_LC_PM_CNTL*`, and `BIF1_NBIO_CLKREQb_MAP_CNTL*` export link/status, warm/reset protection, hidden config decode, and CLKREQb mapping fields.
- `BIF1_PCIE_P_*`, `BIF1_PCIE_RX_AD`, `BIF1_PCIE_SDP_*`, and `BIF1_PCIE_TX_*` export low-level PCIe PHY/protocol, RX action/drop/UR policy, sideband data path, transmit tracking/status, and TLP snapshot fields.
- `BIF1_PCIE_PERF_*` exports performance counter control fields and 32-bit counter masks for TXCLK1 through TXCLK10 plus LC/CI port selectors.
- `BIF1_PCIE_STRAP_*` exports strap feature enables for function 0, NTB, miscellaneous PCIe capabilities, PI test controls, and I2C debug strap fields.
- `BIF1_PCIE_PRBS_*` exports PRBS test control, status, bit count, user pattern, and per-lane error counter masks.
- `BIF1_SWRST_*` exports software reset command/status/control fields for BIF resets, PCS resets, AXI/PCFG/LNCT/MNTR/HLTR/CPM/PHY/strap-valid reset paths, reset enable classes, training holds, and endpoint reset triggers.
- `BIF1_CPM_*`, `BIF1_LC_CPM_CONTROL_*`, `BIF1_PCIE_PGMST_CNTL`, and `BIF1_PCIE_PGSLV_CNTL` export clock and power management controls, dynamic gating per link/port, LCLK deep-sleep fields, power-gate idleness controls, and power-gate state indicators.
- `BIF1_SMN_APERTURE_ID_*`, `BIF1_SMU_*`, `BIF1_HP_SMU_COMMAND_UPDATE`, and `BIF1_SMU_PCIE_FENCED*` export SMN aperture routing IDs, SMU hot-plug status/commands/interrupt indicators, and SMU-controlled fenced feature gates.
- The `NB_*`, `SW_*`, `CAM_*`, `PCIE_VDM_*`, `STALL_CONTROL_XBARPORT*`, `SMU_BASE_ADDR_*`, `FASTREG*_BASE_ADDR_*`, `TRAP_*`, and `TRAP0` through `TRAP5` families belong to NB miscellaneous config/decoder blocks and expose field masks for northbridge control, memory apertures, software interrupt status, CAM matching, VDM routing, crossbar stall injection, MMIO base setup, and trap match/request/response handling.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generated ordering:

1. Continue a PCIe BIF1 register family already started before line 111163.
2. Emit shift and mask pairs for each register field, usually grouped under a `//REGISTER_NAME` comment.
3. Repeat identical or near-identical groups for multiple counters, lanes, ports, virtual channels, and trap comparators.
4. Switch address blocks with comments such as `// addressBlock: nbio_iohub_nb_fastreg_fastreg_cfgdec` and `// addressBlock: nbio_iohub_nb_misc_misc_cfgdec`.
5. End mid-family after `TRAP5_ADDRESS_HI__Trap5AddrHi__SHIFT`.

Ordering is not executable, but it is useful for generated-header validation and for cross-checking symmetry. Many consumers refer to macros by exact name, while maintainers and generator diff tooling rely on register-family order to detect missing or reordered definitions.

## State And Data Model

The data model is a flat macro table for 32-bit register fields:

- Every `__SHIFT` macro gives the least-significant bit position for a field.
- Every `_MASK` macro gives the corresponding 32-bit mask literal with an `L` suffix.
- Single-bit fields use one-bit masks; multibit fields use contiguous masks such as byte, nibble, 16-bit, 20-bit, or 30-bit ranges.
- Full-register payload/status fields commonly use `0xFFFFFFFFL`, while low-address fields such as `*_ADDR_LO` often start at shift `0x2` with mask `0xFFFFFFFCL` to reflect alignment.

Important state families visible here:

- PCIe link and power state: inactive/turn-on lane status, link width continuation from the previous chunk, CLKREQb maps for ports 0-11, LCLK/TXCLK/REFCLK gating, L1/L1.1/L1.2 power gates, per-port TXCLK gating for ports A-P, RX margining capabilities/settings, presence-detect selectors, and link/traffic idle indicators.
- PCIe protocol policy: RX message/drop/unsupported-request behavior for PME, VDM, ECRC, ACS/DRS, sideband LTAR, poisoned atomics, and message prefix handling; TX attribute override controls for F0 and SWUS traffic; SDP slave/root-complex attribute overrides for RO/SNR/IDO behavior.
- Diagnostics and observability: last RX/TX TLP capture registers, performance event selectors/counters, PRBS enable/status/error counters, transmit tracking address and status, buffer/decoder/misc error status, and line-counter controls.
- Reset state: BIF global/calib/core/register/PHY/sticky/config/SDP-credit resets, per-port config/COR resets, per-PCS resets 0-15, AXI and block reset bits, reset command completion/wait/PERST indicators, write-enable/reset-cause/atomic-enable control mirrors, training hold bits A-K, and endpoint hot/link-down/link-disable reset controls.
- Strap and capability state: F0/NTB PCIe feature straps for MSI, VC, DSN, AER, ACS, BAR, DPA, ATS, page request, PASID, ECRC, CPL abort, multicast, atomic operations, ARI, SR-IOV, MSI map, DLF, 16/32GT, margining, NPEM, clock PM, master 64-bit addressing, compliance, DRS/FRS/RTR, and related queue/timing values.
- NB miscellaneous state: MMIO and DRAM aperture base/limit fields, top-of-memory controls, southbridge and upstream switch location fields, programmable device remaps for PBr0-PBr19 except PBr9 in this chunk, software NMI/SMI/SCI/GIC/SYNCFLOOD status/control, APML NMI status, scratch registers, and revision ID.
- Trap/debug state: CAM control and match target registers, dropped DMA log registers, trap request address/command/attribute/length/VC/security/unit/data-parity fields, request/response data payload windows, response trigger/status fields, and repeated trap comparator definitions for TRAP0 through the beginning of TRAP5.

## Dependencies

- The file depends on the outer include guard, license, and generator context outside this line range. This chunk does not open or close any conditional preprocessor block.
- These macros pair with register offset/name definitions elsewhere in the same ASIC register tree, likely `nbio_7_7_0_offset.h` and adjacent NBIO headers. This chunk gives field positions, not register addresses.
- Runtime meaning depends on AMDGPU code that reads/writes PCIe, NBIO, SMU, reset, power, and trap registers using these field constants.
- The BIF1/NBIO naming convention and repeated generated groups are shared with earlier and later chunks of this oversized header. Cross-chunk continuity is needed to understand the full BIF1 register field surface.

## Risks And Fragility

- This is generated hardware-interface data. A wrong shift or mask can compile cleanly while causing incorrect register programming, broken reset sequencing, misleading status reads, or unsafe power-management behavior.
- The range contains many highly repetitive families: performance counters, PRBS error counters, reset controls, per-port gating, stall-control registers, trap data windows, and trap comparator blocks. Mechanical edits can easily introduce one-off asymmetry.
- Some macro names contain doubled `MASK` tokens because the hardware field itself is named `*_MASK`, for example `BIF1_NBIO_CLKREQb_MAP_CNTL2__PCIE_CLKREQB_0_CNTL_MASK_MASK` and `BIF1_PCIE_PRBS_MISC__PRBS_CHK_ERR_MASK_MASK`. These are awkward but likely intentional generated names; cleanup would break consumers.
- `NB_SPARE2` fields are marked `RW1C` in their names. Treating them like ordinary read/write bits in driver code could accidentally clear latched state.
- Reset-related fields mix command bits, enable bits, write-enable bits, atomic-enable bits, status bits, and wait/complete indicators. Using a mask from a similarly named reset-control family in the wrong register would be hard to catch by type checking because all exports are integer macros.
- Address fields split into low/high registers and often have alignment shifts. Callers must combine them using the matching field definitions rather than assuming full unshifted 64-bit address words.
- Trap and CAM controls expose debug/match/interrupt behavior. Misprogrammed masks could trap broad traffic ranges, generate unexpected SMU interrupts, or hide diagnostics.
- The chunk ends after a `__SHIFT` for `TRAP5_ADDRESS_HI` without its mask, so any independent review of TRAP5 definitions is incomplete until the next chunk is considered.

## Unresolved Cross-Chunk References

- Lines before 111163 contain the start of `BIF1_PCIE_LC_STATUS1`; this chunk begins with its remaining link width masks before `BIF1_PCIE_LC_STATUS2`.
- The `BIF1_PCIE_STRAP_MISC2` field list and masks are wholly inside this chunk, but its meaning depends on PCIe capability definitions and possibly strap defaults in other generated files.
- `BIF1_SWRST_CONTROL_2` and `BIF1_SWRST_CONTROL_3` are paired atomic-enable mirrors for the reset families defined immediately before them; complete reset behavior must be merged with earlier/later BIF reset offset/default chunks.
- The `BIF1_LC_CPM_CONTROL_*` per-port A-P fields imply link/port naming and lane topology that are not defined in this slice.
- The `NB_PROG_DEVICE_REMAP_PBr*` sequence skips PBr9 in this chunk; whether that is intentional requires checking adjacent generated register specifications or nearby chunks.
- `TRAP5_ADDRESS_HI__Trap5AddrHi_MASK` and subsequent TRAP5 command/mask registers are expected after line 113633 and must be resolved by the next chunk.
- Register offsets, reset/default values, and field semantics are not present here; later merged research should correlate this mask header with the corresponding NBIO offset/default headers and AMDGPU call sites.

# Chunk Research: chunk_45e7ba53c46d_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 31993-34376

## Scope

This chunk is a generated AMD NBIO 4.3.0 register shift/mask header segment. It contains only preprocessor constants, primarily `#define <REGISTER>__<FIELD>__SHIFT` and `#define <REGISTER>__<FIELD>_MASK`, plus register and address-block comments. There are no C functions, structs, enums, inline helpers, or executable statements in this slice.

The line range starts inside the `PCIE_LC_CNTL7` register definition: earlier fields and the `//PCIE_LC_CNTL7` marker are above the chunk, while this chunk contains later `PCIE_LC_CNTL7` shifts and all of its masks. The line range ends inside `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY`: it includes the register comment and three shift fields, but its remaining shift/mask fields continue after this chunk.

## Macro API Surface

- The public API of this chunk is a flat macro namespace for register field packing and extraction. Callers combine a `_MASK` constant with a matching `__SHIFT` constant to set, clear, or decode bitfields in MMIO/config-space registers whose base addresses are defined elsewhere.
- The covered register groups include PCIe link-control (`PCIE_LC_*`), strap (`PCIEP_STRAP_*`, `PCIE_STRAP_*`, `PSWUSP0_PCIEP_STRAP_MISC`), TX/RX datapath/control/status (`PCIE_TX_*`, `PCIE_RX_*`, `PCIE_P_*`, `PCIE_SDP_*`, `PCIE_CI_CNTL`), flow-control and credits (`PCIE_FC_*`, `PCIE_TX_CREDITS_*`), performance counters (`PCIE_PERF_*`), PRBS test registers (`PCIE_PRBS_*`), software reset (`SWRST_*`), clock/power management (`CPM_*`, `LC_CPM_*`, `LNCNT_CONTROL`), SMN aperture and SMU fenced/interrupt registers, and HIP aperture translation registers (`PCIE_HIP_REG0` through `PCIE_HIP_REG8`).
- Address-block comments show the chunk transitions from an earlier PCIe register area into `nbio_pcie0_pciedir` at line 32686 and then into `nbio_pcie0_pswuscfg0_cfgdecp` at line 34372.

## Control Flow

There is no runtime control flow in this chunk. Its compile-time flow is simple textual inclusion by driver code that needs NBIO 4.3.0 register field constants. The ordering still matters for research because it mirrors hardware register layout:

- The chunk begins with link-training and strap-related link controller fields.
- It proceeds into PCIe TX credit, RX completion/control, config, power-management, and diagnostic state registers for `nbio_pcie0_pciedir`.
- It then lists repeated counter families: previous LTSSM state history registers, PRBS lane error counters, reset command/control bitmaps, per-port clock-gating masks, and TXCLK performance counter instances.
- The final lines introduce the next address block and the beginning of config-decode primary/secondary/subordinate bus-number latency fields.

## State Represented

- Link training and equalization state: `PCIE_LC_CNTL7` through `PCIE_LC_CNTL12`, force coefficient registers for 16 GT/s and 32 GT/s (`PCIE_LC_FORCE_COEFF2/3`, `PCIE_LC_FORCE_EQ_REQ_COEFF2/3`), scheduled RXEQ evaluation, ESM entry/rates/recalibration, loopback equalization, LSLD fields, and lane-management behavior.
- L1 PM substates and clock request behavior: `PCIE_LC_L1_PM_SUBSTATE` through `PCIE_LC_L1_PM_SUBSTATE5`, including L1.1/L1.2 override/powerdown/defer controls, `T_POWER_ON` values and FCH target addresses, LTR thresholds, CLKREQ filtering, refclk increment modes, and L1SS electrical-idle handling.
- Strap and capability state: `PCIEP_STRAP_LC`, `PCIEP_STRAP_LC2`, `PSWUSP0_PCIEP_STRAP_MISC`, `PCIE_STRAP_F0`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, and `PCIE_STRAP_I2C_BD` expose lane reversal/negotiation, compliance, OBFF/LTR/CCIX support, I2C board straps, PME/DPC/ACS/AER-style capability enables, speed support, BAR sizing, and other port identity/capability fields.
- TX/RX and flow-control state: TX sequence/replay/ACK latency, NOP DLLP, outstanding request number, advertised/initial/actual credits for posted, non-posted, and completion traffic, VC1 credit fields, RX NAK counters, last RX/TX TLP snapshots, RCB completion behavior, ATS/LTR handling, sideband arbitration, SDP controls, and master/slave idle/credit status.
- Reset and power/clock state: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_0/1`, `SWRST_CONTROL_0` through `SWRST_CONTROL_6`, endpoint reset command/control, `CPM_CONTROL`, `CPM_CONTROL_EXT`, `CPM_SPLIT_CONTROL`, and `LC_CPM_CONTROL_0/1` define software reset requests, reset enable classes, wait/complete/status bits, port and PCS reset bitmaps, dynamic TXCLK/RXP clock gating, CPM hysteresis/latency, and split clock-power gating options.
- Diagnostics and test state: `PCIE_LC_STATE6` through `PCIE_LC_STATE11` expose previous link-controller states 24-47; `PCIE_LC_STATUS1/2` expose lane reversal and active/inactive lane width state; `PCIE_PRBS_*` exposes clear/status/freerun/misc/user-pattern/bit-count/error-count fields for lanes 0-15; `PCIE_PERF_CNTL_TXCLK1` through `TXCLK10` and count registers expose event selectors, full bits, and 32-bit counters.
- Aperture/security/fenced state: `SMN_APERTURE_ID_A/B`, `PCIE_HIP_REG0` through `PCIE_HIP_REG8`, `PCIE_WPR_CNTL`, `SMU_PCIE_FENCED1_REG`, and `SMU_PCIE_FENCED2_REG` describe aperture IDs, HIP APT base/limit/enable/PASID/request mode fields, write-protect reset controls, and SMU-controlled crossfire/overclocking gate bits.

## Dependencies

- This header depends on the companion NBIO address header for register offsets; this chunk only provides field positions and masks, not register addresses.
- Consumers are expected to use AMDGPU register access helpers and normal C bit manipulation. The macros do not themselves enforce read-modify-write ordering, access width, privilege, reset sequencing, or hardware side effects.
- Field names assume AMD's generated ASIC register naming contract. Repeated register families rely on naming consistency, for example `SWRST_COMMAND_*` versus `SWRST_CONTROL_*`, `PCIE_PERF_CNTL_TXCLKn` plus `PCIE_PERF_COUNT0/1_TXCLKn`, and `_ADVT`, `_INIT`, and status variants for PCIe credit registers.
- Hardware semantics are external to the header. For example, whether a bit is read-only, write-one-to-clear, strap-sampled, sticky, dangerous during link training, or only valid for certain ports/speeds is not encoded in these macros.

## Risks and Invariants

- The chunk is generated data, so correctness depends on exact bit positions. Any drift between `_SHIFT` and `_MASK` for the same field would silently corrupt register programming. Multi-bit fields such as scheduled RXEQ intervals, LTR thresholds, credit counts, reset bitmaps, APT request modes, and per-port gating masks are especially sensitive.
- Several registers control disruptive hardware behavior: software resets, PHY/PCS resets, strap toggles, link disable/down/hot-reset selection, L1/L1.2 powerdown behavior, clock gating, overclocking gates, and write-protect reset causes. Incorrect writes can hang PCIe links, lose devices, or interfere with firmware-managed sequencing.
- Many fields are status or diagnostic snapshots, including last TLP, PRBS counters, state-history registers, credit status, and performance counter full bits. Treating status fields as writable control bits would be a caller bug; the header does not distinguish access type.
- The software reset families encode similar bit positions across command and enable/control registers. Callers must use the correct family: `SWRST_COMMAND_*` triggers or reports reset actions, while `SWRST_CONTROL_*` variants enable reset classes such as RCEN/ATEN-style controls.
- Repeated lane/port bitmaps assume the hardware lane/port mapping used by NBIO 4.3.0. Examples include `RESETPCS0` through `RESETPCS15`, port 0-8 CFG reset bits, TXCLK port A-P gating fields, and PRBS error counters 0-15.
- The beginning and ending of this chunk are not self-contained. `PCIE_LC_CNTL7` starts before line 31993, and `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` continues after line 34376.

## Unresolved Cross-Chunk References

- `PCIE_LC_CNTL7` is partially defined before this chunk. Its early `__SHIFT` fields and register marker are above line 31993; this chunk only contains later shifts and the masks.
- `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` is partially defined after this chunk. This line range includes `PRIMARY_BUS`, `SECONDARY_BUS`, and `SUB_BUS_NUM` shifts, but not the `SECONDARY_LATENCY_TIMER` shift or any masks.
- Register address definitions, register instance mapping, and actual AMDGPU call sites are outside this source slice. To determine who reads or writes these fields, inspect the matching `nbio_4_3_0_offset.h`/related headers and AMDGPU NBIO/PCIe implementation files.
- Access semantics such as read-only, write-one-to-clear, firmware ownership, reset defaults, and clock-domain constraints are not present in this generated mask header and must be resolved from hardware documentation or driver usage in other chunks.

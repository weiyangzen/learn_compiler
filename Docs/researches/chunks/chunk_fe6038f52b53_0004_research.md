# Chunk Research: chunk_fe6038f52b53_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 8642-11465

## Scope

This chunk is a generated-style AMD NBIO 6.1 default-value header slice. It contains C preprocessor constants only: no functions, structs, enums, conditionals, storage, or executable statements are defined in this range.

The public surface is `#define smn..._DEFAULT <hex-value>` macros for NBIO/DXIO/PCS/DWC E12MP PHY reset/default values. The range has 2,806 default macro definitions and 6 visible `addressBlock` comments. It starts in the middle of the `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B5` register-memory table and ends in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_DIG_MEM_CMN6_B6`.

## APIs And Data Defined

The API is a compile-time macro namespace used by AMDGPU NBIO 6.1 code and register tooling:

- `smnDWC_E12MP_PHY_X4_NS_X4_0_*_DEFAULT` values for the tail of the first x4 PHY instance visible in this chunk.
- `smnDXIO_*`, `smnPCS_*`, `smnKPFIFO0_*`, and `smnKPNP_SNPS0_*` default constants for PCS/LCU/KP blocks.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_*_DEFAULT` values for the second x4 PHY instance visible in this chunk.

Major visible regions:

- Lines 8642-9325 continue the `X4_0` DWC E12MP PHY default table. The range begins at `RAWCMNX_DIG_MEM_CMN4_B5_R17`, continues through `CMN4_B6/B7`, full `CMN5_B0` through `CMN5_B7`, full `CMN6_B0` through `CMN6_B6`, and then exposes `RAWLANEX` PCS, FSM, AON, IRQ, PMA-transfer, TX-control, and RX-control defaults.
- Lines 9328-9363 define the `nbio_pipe_pcs_lcu_pcie_pcs_prime_phyx4_pcs_prime_dir` block: DXIO hardware/linkage defaults, PCS lane-group mapping, capability/aperture defaults, and soft-reset/LCU controls.
- Lines 9365-9371 define `nbio_lcu_kpfifo_kpfifo0_kpfifo_dir`: primary TX FIFO HSCID/control lane defaults and PCS/PMA soft reset.
- Lines 9374-9385 define `nbio_lcu_kpnp_kpnp0_kpnp_dir`: KPNP hardware version, PHY info, lane ID/request/status, PMA controls, PHY/lane soft-reset defaults, and reset control.
- Lines 9388-9423 define `nbio_pipe_pcs_pcs_core0_dir`: PCIe x16 PCS identity, global control defaults, and per-lane control values `LANE0_CONTROL` through `LANE15_CONTROL`.
- Lines 9426-9505 define `nbio_pipe_pcs_pcs_pciex16_gaskt_pcs_pciex16_gaskt_dir`: PCS gasket global controls, status, per-lane `CNTRL1`, and per-lane coefficient tables `COEFF1` through `COEFF3`.
- Lines 9508-11465 define most of `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns1_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`: `X4_1` supervisor PLL/SSC/rtune defaults, complete lane 0 through lane 3 digital and analog defaults, raw common/lane PCS/FSM/AON/IRQ/PMA/TX/RX defaults, and common memory-table rows through `RAWCMN_DIG_MEM_CMN6_B6_R7`.

The DWC PHY lane subblocks are regular and lane-indexed. `LANE0`, `LANE1`, `LANE2`, and `LANE3` each expose ASIC override/input/output defaults, TX/RX power-state and timing values, RX VCO calibration, RX CDR/DPLL/adaptation defaults, RX stat counters/masks, analog TX/RX defaults, and TX/RX equalization/status defaults.

## Control Flow

There is no runtime control flow in this chunk. The order is generated register-map order:

1. Finish part of the `X4_0` DWC PHY default map.
2. Emit PCS/LCU/KPFIFO/KPNP/PCS-core/PCS-gasket default blocks.
3. Emit the `X4_1` DWC PHY default map until the chunk boundary cuts through `RAWCMN_DIG_MEM_CMN6_B6`.

Runtime sequencing lives in consumers such as NBIO initialization, power management, reset, link training, and register dump/debug paths. Those consumers decide whether these reset/default values are only documentation, sanity baselines, or write values for particular hardware programming sequences.

## State And Data Effects

This header slice has no direct state effects. It does not read or write MMIO/SMN registers, allocate memory, mutate driver objects, take locks, or branch.

The constants indirectly describe expected hardware reset/default state for PCIe PCS, DXIO linkage, LCU/KP plumbing, and DWC E12MP PHY common/lane registers. If used for programming or validation, incorrect defaults could affect PCIe lane mapping, link bring-up, PLL/SSC behavior, lane power states, RX adaptation, CDR/DPLL tuning, analog equalization, interrupt masking/clearing, reset behavior, and diagnostic status interpretation.

Most default values are 16-bit-looking payloads in 32-bit macro literals. The matching shift/mask file indicates many DWC E12MP PHY fields are 16-bit `DATA` or low-width bitfields, while PCS global defaults use wider 32-bit values such as `smnPCS_PCIEX16_GLOBAL_CONTROL0_DEFAULT` and lane coefficient defaults.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes `nbio/nbio_6_1_default.h` alongside `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h`.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` includes this default header through the Vega10 powerplay include umbrella.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h` is the sibling SMN-address namespace that should map the same `smn...` register names to addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h` is the sibling field-definition namespace. It defines masks/shifts for many names present here, including DWC E12MP PHY raw/common/lane fields.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` is the sibling offset namespace for other NBIO register-access paths.
- Higher-level consumers use AMDGPU register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, and field helpers from the included AMDGPU headers. This chunk itself does not call those helpers.

## Risks And Invariants

- Naming synchronization is the main invariant. A `*_DEFAULT` macro must correspond to the same register token in `nbio_6_1_smn.h` and the same field token in `nbio_6_1_sh_mask.h` where masks exist.
- The chunk boundary is mid-table at both ends. Local analysis must not treat `CMN4_B5` for `X4_0` or `CMN6_B6` for `X4_1` as complete within this report.
- DWC `RAWCMN*`/`RAWLANE*` memory tables are dense generated arrays in `CMN<n>_B<n>_R<n>` form. Off-by-one generation, row truncation, or instance-number drift can compile cleanly while changing PHY microcode/configuration defaults.
- The `X4_0` prefix uses `RAWCMNX` while the `X4_1` prefix uses `RAWCMN` in this visible range. That spelling difference appears generated and should not be normalized without checking the sibling address and mask headers.
- Per-lane groups should remain structurally identical across `LANE0` through `LANE3` unless hardware metadata intentionally differs. Manual edits risk breaking lane symmetry.
- PCS lane defaults encode lane identity and link-training coefficients. Misaligned `LANE<n>` values could affect lane ordering, equalization presets, or link stability.
- IRQ and reset default macros are only values; they do not encode read/write semantics. Consumers must know whether a register is read-only, write-one-to-clear, sticky, or side-effecting from hardware metadata outside this file.
- Default constants are not automatically applied by inclusion. Any code assuming inclusion initializes hardware would be wrong.

## Unresolved Cross-Chunk References

- The beginning of the `X4_0` DWC E12MP PHY map is before line 8642, including its address-block comment and earlier `RAWCMNX_DIG_MEM_CMN4_B5_R0` through `R16` entries.
- The rest of the `X4_1` DWC E12MP PHY map follows line 11465, including the remaining `RAWCMN_DIG_MEM_CMN6_B6` entries, later `CMN6` rows, and subsequent raw common/lane defaults.
- Other DWC PHY instances, if present in the same generated header, are outside this chunk and must be compared separately for instance-level symmetry.
- The exact numeric SMN addresses for these `smn...` names live in `nbio_6_1_smn.h`, not in this default header slice.
- Field-level meanings for these defaults live in `nbio_6_1_sh_mask.h`; this chunk names values but does not explain bit assignments.
- Actual read/write sequencing, hardware reset policy, and any validation against these defaults are in consumer C files such as `nbio_v6_1.c` and powerplay paths, outside this chunk.

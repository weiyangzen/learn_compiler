## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO 6.1 register bitfield header. It contains only C preprocessor constants: `__SHIFT` offsets and `_MASK` values for memory-mapped hardware registers. No functions, structs, includes, or executable logic are visible. The chunk begins mid-definition and ends truncated, so this is a partial view.

Important symbol groups:

- PCIe performance and PRBS: `PCIE_PERF_CNTL_*`, `PCIE_PERF_COUNT*`, `PCIE_PRBS_*` define event selectors, counters, PRBS enable/status/error counters, free-run, user pattern, and bit count fields.
- Software reset: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_*`, `SWRST_CONTROL_*`, `SWRST_EP_*` expose reset commands, reset completion/status, port resets, BIF resets, PCS resets, PHY resets, endpoint reset modes, write-enable gates, and atomic/reconfigure reset controls.
- Clock/power/config plumbing: `CPM_CONTROL`, `SMN_APERTURE_ID_*`, `RSMU_*`, `LNCNT_*`, `SMU_INT_PIN_SHARING_PORT_INDICATOR`, `SMU_PCIE_FENCED*` cover dynamic clock gating, aperture IDs, RSMU behavior, BIOS timer fields, lane-count counters, and SMU interrupt/status indications.
- DWC E12MP PHY x4 block: after the `addressBlock` comment, many `DWC_E12MP_PHY_X4_NS_X4_0_*` macros describe 16-bit PHY register fields for supervisor digital/analog controls, MPLLA/MPLLB PLL configuration, spread-spectrum clocking, RTUNE, analog overrides, lane 0 TX/RX overrides, power states, LBERT, VCO calibration, CDR, DPLL, and adaptation controls.

Dependencies and integration role:

- These macros are intended to be consumed by AMDGPU/NBIO register access code that composes MMIO register values using mask/shift pairs.
- The naming suggests this file pairs with address-definition headers elsewhere, because this chunk defines bit layouts but not register addresses.
- The constants form part of the hardware programming contract: changing a mask or shift changes the binary values written to PCIe/NBIO/PHY registers.

Risks:

- Reset and PHY-control fields are high impact. Incorrect use of `SWRST_*`, `PHY_RESET`, clock gating, PLL, or power-state bits can hang PCIe links or leave hardware inaccessible.
- Many fields are marked `RESERVED_*`; callers should preserve reserved bits during read-modify-write sequences.
- Some masks are 32-bit with `L` suffix and others are 16-bit PHY masks. Callers need to respect register width and avoid truncation or accidental sign/type promotion issues.
- Override-enable fields such as `OVRD_EN`, `*_OVRD_EN`, `WR*EN`, and `*_ATEN` are easy to misuse because setting data bits without the matching enable bit may have no effect, while enabling overrides with stale data may force unsafe hardware state.
- The chunk only shows lane 0 for many PHY lane definitions; do not assume other lanes are absent or identical without checking the rest of the file.

Study notes:

- The file follows a consistent pattern: `REGISTER__FIELD__SHIFT` gives the bit index, and `REGISTER__FIELD_MASK` gives the unshifted field mask in register position.
- Typical extraction is `(value & FIELD_MASK) >> FIELD__SHIFT`; typical insertion should clear the mask first, then OR `(field << FIELD__SHIFT) & FIELD_MASK`.
- Repeated MPLLA/MPLLB and override/ASIC-in pairs are useful for comparing hardware-controlled inputs versus software-forced override paths.
- Treat this header as hardware ABI data, not policy logic: behavior depends on the caller sequence and the hardware block documentation, neither of which is visible in this chunk.

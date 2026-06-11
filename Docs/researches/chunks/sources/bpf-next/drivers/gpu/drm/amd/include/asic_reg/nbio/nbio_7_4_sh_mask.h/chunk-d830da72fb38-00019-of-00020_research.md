## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO 7.4 register bitfield header. It contains only preprocessor constants: `__SHIFT` values and corresponding bit `MASK` values for PCIe/NBIO registers. The file’s role is to let driver code compose, extract, and test hardware register fields without hard-coded bit math.

Important visible register groups:

- PCIe performance counters: `PCIE_PERF_CNTL_*`, `PCIE_PERF_COUNT0_*`, `PCIE_PERF_COUNT1_*`, and `PCIE_PERF_CNTL_EVENT{0,1}_PORT_SEL`.
  These define event selectors, upper counter bits, full 32-bit counter masks, and per-clock-domain port selectors for `TXCLK`, `MST_R_CLK`, `MST_C_CLK`, `SLV_R_CLK`, `SLV_S_C_CLK`, `SLV_NS_C_CLK`, and `TXCLK2`.
- PCIe HIP aperture registers: `PCIE_HIP_REG0` through `PCIE_HIP_REG8`.
  These expose APT base/limit high/low fields, enable bits, PASID mode, request AT/IO modes, and HIP mask fields.
- PRBS diagnostics: `PCIE_PRBS_*`.
  Includes PRBS clear/status/free-run/misc/user-pattern/bit-count/error-count registers. Error counters are repeated for lanes or channels `0` through `15`.
- Software reset control: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_*`, `SWRST_CONTROL_*`, and endpoint reset controls.
  These define reset trigger/status bits, reset-enable controls, write-enable/atomic/reconfigure controls, BIF reset domains, AXI/PCFG/LNCT/MNTR/HLTR/CPM/PHY reset bits, and training hold bits.
- Clock/power management: `CPM_CONTROL`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, and `RSMU_POWER_GATING_CONTROL`.
  These cover dynamic clock gating, L1/L1.1/L1.2 power gating, idle indicators, power-gate hysteresis, and MAC/PHY power-gate controls.
- SMN/RSMU/LNC/int routing: `SMN_APERTURE_ID_*`, `RSMU_*`, `LNCNT_*`, `LNC_*_WACC_REGISTER`, `SMU_INT_PIN_SHARING_PORT_INDICATOR`, and `SMU_PCIE_DF_Address`.
  These define aperture IDs, RSMU message/invalid-access behavior, BIOS timer fields, lane count/window/weight counters, interrupt sharing status, and a DF-address field.
- SR-IOV virtual-function address blocks for `VF0` through part of `VF7`.
  Repeated blocks include `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, RCC error logs, doorbell aperture enable, config memory size/reserved, IOV function identifier, BME status, atomic error logs, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for `CP0`-`CP9` and `SDMA0`-`SDMA1`, transaction-pending bits, GFX address LUT bypass, mailbox data/control/interrupt registers, VM/HV mailbox fields, and MSI-X vector table/PBA fields.

Dependencies are entirely preprocessor-level. This header depends on consumers knowing the register addresses from companion AMD ASIC register headers; this file only provides field positions and masks. Typical integration is through AMDGPU register access helpers that read a 32-bit register, mask/shift fields, and write modified values back.

Risks and sharp edges:

- The constants encode hardware ABI. Any wrong shift or mask can cause incorrect MMIO programming, missed interrupts, bad reset sequencing, broken SR-IOV behavior, or PCIe/link instability.
- Many fields are repeated across VFs with identical layouts but distinct macro prefixes. Copy/paste mistakes are hard to spot visually.
- Several registers include status/clear bit pairs, such as atomic error and BME status fields. Driver code must distinguish read-status bits from write-clear bits.
- `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on expected integer width/sign behavior in C macro use; consumers should keep operations in unsigned 32-bit contexts.
- The chunk starts mid-file and ends mid-definition at `#define RCC_DE`, so surrounding include guards, address definitions, and the rest of the `VF7` MSI-X block are not visible here.

Study notes: this is not algorithmic code; the useful mental model is a register schema. Group macros by hardware function first, then by repeated VF instance. For compiler or tooling work, this file is a stress case for large macro tables, long identifiers, duplicated generated patterns, and ABI-sensitive constants that should be parsed exactly rather than reformatted or inferred.

# Research: sources/bpf-next/drivers/soc/qcom/spm.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/spm.c`
Purpose: Qualcomm SAW/SPM power controller driver that programs low-power sequences and, on supported v1.1 hardware, exposes voltage control through the regulator framework.

Important symbols/configuration: `struct spm_reg_data` packages SoC-specific register offsets, control words, PMIC data, micro-sequences, low-power start indices, and optional regulator metadata. Multiple static `spm_reg_*` instances encode per-SoC register programming. `spm_set_low_power_mode()` writes `SPM_REG_SPM_CTL` start index and enable bit. Regulator path uses `spm_set_voltage_sel()`, `smp_set_vdd_v1_1()`, and `spm_register_regulator()`; voltage writes are forced onto the owning CPU via `smp_call_function_single()`.

Dependencies/integration: Bound by DT `compatible` entries in `spm_match_table`; uses MMIO programming, regulator core, CPU topology (`qcom,saw` phandles), and platform init via `arch_initcall`.

Risks/study notes: `__iowrite32_copy()` writes the sequence array as 32-bit words from a `u8 seq[]`; correctness depends on array packing and unused zero padding. Voltage programming is CPU-affine and assumes target CPU is online/reachable. `spm_register_write_sync()` busy-loops indefinitely until readback matches. AVS handling in `smp_set_vdd_v1_1()` temporarily disables AVS and polls `STS1`; failure logs but still re-enables AVS.

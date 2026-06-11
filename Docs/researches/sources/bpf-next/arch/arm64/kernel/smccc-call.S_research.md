# Research: sources/bpf-next/arch/arm64/kernel/smccc-call.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/smccc-call.S`
Purpose: assembly ABI shims for SMCCC SMC/HVC calls, exporting both classic result-return wrappers and SMCCC 1.2 register-block wrappers. `SMCCC` executes `smc`/`hvc`, stores `x0`-`x3` into `struct arm_smccc_res`, and conditionally persists `x6` into a Qualcomm quirk structure when `ARM_SMCCC_QUIRK_QCOM_A6` is requested; `SMCCC_1_2` loads/stores `x0`-`x17` from `struct arm_smccc_1_2_regs`. Dependencies are the offset constants in `linux/arm-smccc.h` and `asm-offsets.h`, plus the exact arm64 calling convention for stacked `res`/`quirk` pointers. Study note: these wrappers are pure ABI glue, so the main risk is silent breakage if C struct layouts or register expectations change.

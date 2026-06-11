# Research: sources/bpf-next/arch/arm/kernel/smccc-call.S

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/smccc-call.S`
- Purpose: AArch32 SMCCC call wrappers for SMC and HVC invocations.
- Important symbols/config: macro `SMCCC`, entries `__arm_smccc_smc` and `__arm_smccc_hvc`, Qualcomm quirk saveback handling via `ARM_SMCCC_QUIRK_QCOM_A6`.
- Dependencies: SMCCC argument/result ABI, opcode macros `__SMC`/`__HVC`, unwind annotations.
- Integration role: common assembly shim used by the C SMCCC API to pass r0-r7 arguments, preserve clobbers, optionally record quirk state, and store result registers to `struct arm_smccc_res`.
- Risks: stack argument offsets are hard-coded; quirk handling assumes specific structure layout.
- Study notes: results are written through a pointer loaded from the caller stack after restoring r4-r7.

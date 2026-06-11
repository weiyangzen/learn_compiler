# Research: sources/bpf-next/include/linux/arm-smccc.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/arm-smccc.h`
- Purpose: central definition of the ARM Secure Monitor Call Calling Convention, including function-ID composition, standard/vendor call IDs, versioning, quirk handling, and inline invocation helpers for SMC/HVC.
- Important symbols: `ARM_SMCCC_CALL_VAL`, owner/type/version constants, many predefined IDs (arch workarounds, KVM vendor calls, TRNG, PV time), `struct arm_smccc_res`, `struct arm_smccc_1_2_regs`, `struct arm_smccc_quirk`, low-level `__arm_smccc_smc/hvc`, and macro frontends `arm_smccc_*`, `arm_smccc_1_1_invoke`, `arm_smccc_1_2_invoke`.
- Dependencies/integration: depends on `linux/args.h` for variadic macro dispatch, UUID helpers, linkage types, and architecture opcode headers; used by firmware, PSCI, hypervisor, KVM, and security code.
- Risks/study notes: this header mixes ABI constants with tricky inline asm/register binding. Study the config split carefully: some calls are real functions, others collapse to zeroed results or `NOT_SUPPORTED`. The variadic interface assumes strict argument counts and register ordering.

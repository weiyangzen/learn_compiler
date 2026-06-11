# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/arm-smccc.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/arm-smccc.h`
- Purpose: nVHE wrappers around SMCCC SMC calls with hyp trace enter/exit hooks.
- Important symbols/config:
  `hyp_smccc_1_1_smc(...)`, `hyp_smccc_1_2_smc(...)`.
- Dependencies/integration:
  uses `trace_hyp_exit/enter` and standard `arm_smccc_*` helpers.
- Risks:
  wrappers assume tracing callbacks are safe around EL2-to-firmware transitions.
- Study notes:
  simple instrumentation shim; behavior is otherwise identical to normal SMCCC helpers.

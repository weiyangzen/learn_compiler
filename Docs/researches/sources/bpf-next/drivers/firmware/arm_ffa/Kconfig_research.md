# Research: sources/bpf-next/drivers/firmware/arm_ffa/Kconfig

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_ffa/Kconfig`
- Purpose: Kconfig for the Arm FF-A transport stack.
- Important symbols/config: `ARM_FFA_TRANSPORT` is the main tristate gated on `OF` and `ARM64`; hidden `ARM_FFA_SMCCC` defaults on with `HAVE_ARM_SMCCC_DISCOVERY`.
- Dependencies/integration: determines whether the FF-A bus/core/module objects are built and whether the SMCCC transport backend is included.
- Risks: ARM64-only and OF-dependent in this snapshot, so code paths assume a narrow platform set; transport availability hinges on SMCCC discovery support.
- Study notes: `ARM_FFA_SMCCC` is not user-facing but materially changes `common.h` behavior and whether `ffa_transport_init()` resolves.

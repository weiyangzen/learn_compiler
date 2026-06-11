# Research: sources/bpf-next/tools/include/linux/arm-smccc.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/arm-smccc.h`
- Constant definitions for the ARM SMC Calling Convention in tools builds. It provides owner/type/function encoding macros, version constants, standard call IDs, KVM vendor-hyp call IDs, TRNG IDs, and return codes.
- Important symbols: `ARM_SMCCC_CALL_VAL()`, `ARM_SMCCC_VERSION_*`, `ARM_SMCCC_VENDOR_HYP_UID_KVM_*`, and `SMCCC_RET_*`.
- Study note: no executable code, but this is ABI-heavy and must match the published Arm SMCCC spec.

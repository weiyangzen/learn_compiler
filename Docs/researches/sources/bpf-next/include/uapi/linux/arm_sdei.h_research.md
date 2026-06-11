# Research: sources/bpf-next/include/uapi/linux/arm_sdei.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/arm_sdei.h`
- Purpose: ARM Software Delegated Exception Interface numeric ABI constants.
- Important symbols/configuration: SMCCC function ID base/macros `SDEI_1_0_FN_*`; version field extraction macros; return codes; event registration/status/info constants.
- Dependencies/integration: used by low-level firmware/arm64 code that invokes SDEI calls.
- Risks: pure numeric protocol header; misuse of function IDs or bitfield extraction causes silent firmware-call failures.
- Study notes: think of it as a firmware call-number catalog rather than a Linux ioctl ABI.

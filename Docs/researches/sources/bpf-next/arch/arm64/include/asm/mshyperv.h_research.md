# Research: sources/bpf-next/arch/arm64/include/asm/mshyperv.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mshyperv.h`
- Purpose: arm64-specific Hyper-V guest hooks for VP register access via SMCCC hypercalls.
- Key symbols/config: declares `hv_{get,set}_vpreg*()`, aliases them to MSR-style helpers, explicitly says nested Hyper-V is unsupported on arm64, and defines the vendor-hypervisor SMCCC function ID `HV_FUNC_ID`.
- Integration/risk/study: depends on `arm-smccc.h` and Hyper-V headers; this is a narrow interop layer where ABI correctness matters more than complexity.

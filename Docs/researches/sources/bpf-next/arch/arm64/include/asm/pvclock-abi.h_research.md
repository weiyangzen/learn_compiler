# Research: sources/bpf-next/arch/arm64/include/asm/pvclock-abi.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/pvclock-abi.h`
Purpose: ABI definition for paravirtual stolen-time data. It provides packed `struct pvclock_vcpu_stolen_time` with fixed 64-byte size/alignment padding per ARM DEN0057A. Integration: shared guest/hypervisor memory contract; risk is layout drift.

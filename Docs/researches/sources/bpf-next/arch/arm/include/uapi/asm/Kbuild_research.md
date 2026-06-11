# Research: sources/bpf-next/arch/arm/include/uapi/asm/Kbuild

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/Kbuild`
Purpose: UAPI export/build instructions for ARM asm headers. Important symbols/config: generates `unistd-oabi.h` and `unistd-eabi.h`, exports generic `kvm_para.h`. Dependencies/integration: consumed by Kbuild/UAPI header generation, not runtime code. Risks/study: changes here alter installed userspace headers and syscall ABI artifacts.

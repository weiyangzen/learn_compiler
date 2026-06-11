# Research: sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/lantiq_soc.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/xway/lantiq_soc.h`
Purpose: XWAY/VR9/AR10/GRX/etc. SoC identity and common early register definitions, gated by `CONFIG_SOC_TYPE_XWAY`. It provides chip IDs/types, boot-select encodings, CGU/EBU helpers, early UART base, PMU hooks, VMMC access, and some watchdog/MPS constants, integrating platform code with common Lantiq drivers. Risks/study: this header aggregates many SoC generations, so callers must branch on `ltq_soc_type()`/chip ID carefully.

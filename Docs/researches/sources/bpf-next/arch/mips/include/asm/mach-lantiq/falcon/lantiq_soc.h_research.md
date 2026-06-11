# Research: sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/lantiq_soc.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-lantiq/falcon/lantiq_soc.h`
Purpose: Falcon SoC identity, early-console, register-base, and pinctrl/sysctl interface header gated by `CONFIG_SOC_FALCON`. It defines chip IDs/types, boot-source flags, global membase pointers/macros, pinctrl GPIO range hooks, and a forced `LTQ_EBU_PCC_ISTAT = 0`, integrating Falcon-specific drivers and early boot code with common Lantiq support. Risks/study: many macros dereference KSEG1 addresses directly, so they are only valid very early or for always-mapped regions.

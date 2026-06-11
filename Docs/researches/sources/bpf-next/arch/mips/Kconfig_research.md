# Research: sources/bpf-next/arch/mips/Kconfig

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/Kconfig`
Defines the bulk of MIPS architecture configuration: arch-wide selects, machine-selection choice, platform enables, CPU families, ISA revision flags, endianness, memory/highmem/NUMA/relocation options, SMP, timer frequencies, compat ABIs, appended DTB handling, and bus/MMU basics.

Important patterns visible here are heavy use of `select` to derive capability symbols, a split between platform support (`MIPS_ALCHEMY`, `ATH79`, `MIPS_GENERIC_KERNEL`, etc.) and CPU core support (`CPU_MIPS32_R2`, `CPU_LOONGSON64`, etc.), plus build-time ABI/toolchain probes such as `ARCH_CC_CAN_LINK_*`. Integration role is the main policy layer that shapes the entire MIPS build graph. Risks: very dense select chains can create surprising implicit configs, some options have architecture-correctness constraints buried in `depends on`, and appended-DTB / command-line-source choices materially affect boot behavior.

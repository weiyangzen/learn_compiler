# Research: sources/bpf-next/arch/arm64/boot/dts/hisilicon/Makefile

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/hisilicon/Makefile`
- Purpose: Kbuild manifest for HiSilicon ARM64 device trees.
- Important symbols/configuration: `dtb-$(CONFIG_ARCH_HISI)` conditionally adds seven DTBs, covering HiKey boards, Poplar, and HIP05/HIP06/HIP07 platforms.
- Dependencies/integration role: participates in the ARM64 DT build; enabling `CONFIG_ARCH_HISI` causes these `.dtb` targets to be built and packaged.
- Risks/study notes: purely declarative, but target naming is the build ABI for downstream packaging/scripts; no overlays or composite DTB rules are present here.

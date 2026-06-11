# Research: sources/bpf-next/arch/arm64/boot/dts/nvidia/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/nvidia/Makefile`
Purpose: build manifest for NVIDIA Tegra arm64 DTBs, including overlay-capable boards. It also enables DTC symbol generation (`-@`) for specific base DTBs so overlays can apply.

Important symbols/configuration: `DTC_FLAGS_<board> := -@` marks base trees that need phandle symbols; `dtb-$(CONFIG_ARCH_TEGRA_*_SOC)` lists supported boards across Tegra132/210/186/194/234/264. Integration role is twofold: board selection and overlay-ready compilation behavior.

Risks/study notes: overlay support is opt-in per base DTB, so forgetting a `DTC_FLAGS_*` line can break overlay workflows even if the DTB builds. The Makefile shows a transition from simple board DTBs to compound module/carrier names (`p3509-0000+p3668-0001`), which is worth noting for naming conventions and board-composition patterns.

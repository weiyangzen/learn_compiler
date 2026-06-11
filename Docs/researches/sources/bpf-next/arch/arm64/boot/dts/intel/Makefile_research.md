# Research: sources/bpf-next/arch/arm64/boot/dts/intel/Makefile

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/intel/Makefile`
- Purpose: Kbuild manifest for Intel ARM64 DTS outputs.
- Important symbols/configuration: `CONFIG_ARCH_INTEL_SOCFPGA` builds a grouped list of SoCFPGA Agilex/N5X DTBs; `CONFIG_ARCH_KEEMBAY` adds `keembay-evm.dtb`.
- Dependencies/integration role: drives which Intel DTBs are compiled when the corresponding architecture configs are enabled.
- Risks/study notes: line continuations make the SoCFPGA list easy to extend, but any rename affects build products directly; no overlay composition logic is present.

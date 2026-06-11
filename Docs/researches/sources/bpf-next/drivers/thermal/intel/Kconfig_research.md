# Research: sources/bpf-next/drivers/thermal/intel/Kconfig

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/Kconfig`
- Purpose: top-level Intel thermal config menu for x86 package sensors, SoC DTS, Quark, INT340x ACPI stack, PCH, TCC cooling, HFI, and powerclamp.
- Key symbols/config: `INTEL_POWERCLAMP`, `X86_PKG_TEMP_THERMAL`, `INTEL_SOC_DTS_IOSF_CORE`, `INTEL_SOC_DTS_THERMAL`, `INT340X_THERMAL`, `INTEL_TCC_COOLING`, `INTEL_HFI_THERMAL`.
- Dependencies/integration: mostly x86/ACPI/PCI/NET gated; several entries `select` supporting subsystems like `THERMAL_NETLINK`, `INTEL_TCC`, `IOSF_MBI`, and `ACPI_THERMAL_LIB`.
- Risks/study notes: `X86_THERMAL_VECTOR` is unconditional `def_bool y` under its deps, so downstream options depend on interrupt infrastructure being present; `INT340X_THERMAL` pulls in a wide stack.

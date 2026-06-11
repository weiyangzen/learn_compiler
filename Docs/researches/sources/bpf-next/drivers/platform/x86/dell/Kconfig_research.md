# Research: sources/bpf-next/drivers/platform/x86/dell/Kconfig

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/Kconfig`
- Purpose: Kconfig menu for Dell platform/x86 drivers and related subfeatures.
- Important configuration:
  - Top-level gate: `X86_PLATFORM_DRIVERS_DELL`.
  - Core building blocks: `DELL_SMBIOS`, `DELL_WMI`, `DCDBAS`.
  - Feature drivers: `DELL_LAPTOP`, `DELL_PC`, `DELL_RBTN`, `DELL_SMO8800`, `DELL_UART_BACKLIGHT`, `DELL_WMI_DDV`, `DELL_WMI_SYSMAN`, and `ALIENWARE_WMI`.
  - Backend splits: `DELL_SMBIOS_WMI` vs `DELL_SMBIOS_SMM`; `ALIENWARE_WMI_LEGACY` vs `ALIENWARE_WMI_WMAX`.
- Dependencies/integration:
  - Several configs deliberately allow built-in drivers to depend on modules via `|| foo=n` patterns.
  - `DELL_SMBIOS` is the shared abstraction layer used by `dell-laptop` and `dell-pc`.
  - `DELL_WMI_DESCRIPTOR` is internal and selected by WMI-capable pieces.
- Risks:
  - Multiple overlapping Dell feature paths exist; wrong config mixes can remove expected functionality even when hardware supports it.
  - Comments explain a subtle built-in/module dependency trap around `DELL_SMBIOS`, `ACPI_WMI`, and `DCDBAS`.
- Study notes: this file is the architectural map for the Dell subtree; it shows which drivers are policy layers and which are low-level backends.

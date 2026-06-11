# Research: sources/bpf-next/drivers/net/wireless/intel/Kconfig

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/Kconfig`
- Purpose: top-level Kconfig menu entry for Intel wireless drivers.
- Key symbols/configuration: `config WLAN_VENDOR_INTEL` defaults to `y`; conditional `source` lines include `ipw2x00`, `iwlegacy`, and `iwlwifi` subtrees.
- Dependencies/integration: purely build configuration; it gates whether Intel-specific driver questions appear in `menuconfig`.
- Risks/study notes: saying `N` only hides submenu prompts, as the help text explicitly notes; no code behavior is defined here beyond config visibility.

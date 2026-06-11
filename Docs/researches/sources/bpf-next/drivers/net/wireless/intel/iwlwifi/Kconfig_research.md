# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/Kconfig

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/Kconfig`
- Purpose: top-level configuration menu for the modern `iwlwifi` stack, its opmodes, debug features, and MEI companion module.
- Important symbols/configuration: `IWLWIFI` base tristate; opmodes `IWLDVM`, `IWLMVM`, `IWLMLD`; optional `IWLWIFI_KUNIT_TESTS`, `IWLWIFI_LEDS`, `IWLWIFI_DEBUG`, `IWLWIFI_DEBUGFS`, `IWLWIFI_DEVICE_TRACING`; `IWLWIFI_OPMODE_MODULAR` is a derived helper bool.
- Dependencies/integration: gates which objects in the Makefile are compiled and which runtime capabilities exist. `IWLMEI` is separate and explicitly marked `BROKEN`.
- Risks/study notes: this file shows the architectural split: common transport plus DVM/MVM/MLD opmodes. Debugging and tracing codepaths are heavily compile-time gated, so research on a runtime feature must check the relevant Kconfig path first.

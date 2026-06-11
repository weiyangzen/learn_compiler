# Research: sources/bpf-next/drivers/net/wireless/intel/Makefile

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/Makefile`
- Purpose: Kbuild dispatch for Intel wireless subdirectories.
- Key symbols/configuration: maps `CONFIG_IPW2100` and `CONFIG_IPW2200` to `ipw2x00/`, `CONFIG_IWLEGACY` to `iwlegacy/`, and `CONFIG_IWLWIFI` / `CONFIG_IWLMEI` to `iwlwifi/`.
- Dependencies/integration: this is the build-time link between Kconfig symbols and directory compilation.
- Risks/study notes: `iwlwifi/` is built for two distinct symbols, so consumers need to inspect that subtree to understand how `IWLMEI` reuses it.

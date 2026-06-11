# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/commands.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/commands.h`
Central registry of firmware command groups and subcommand IDs, spanning legacy commands and grouped APIs such as system, datapath, BT coex, debug, and statistics. It is mostly declarative, but it is the namespace map that other files depend on when constructing or decoding command traffic, with documentation comments pointing to expected payload structs. The main study value is cross-referencing IDs used elsewhere in this subset (`UCODE_ALIVE_NTFY`, `BINDING_CONTEXT_CMD`, `TIME_QUOTA_CMD`, `BT_CONFIG`, `D3_CONFIG_CMD`, `DEBUG_HOST_COMMAND`); risk is mostly ID/group/version confusion.

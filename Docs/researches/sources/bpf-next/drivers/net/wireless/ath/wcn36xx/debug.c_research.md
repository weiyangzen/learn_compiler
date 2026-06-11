# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/debug.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/debug.c`
- Purpose: WCN36XX debugfs support for BMPS toggling, firmware dump commands, and firmware feature-cap reporting.
- Important symbols: `read_file_bool_bmps()`, `write_file_bool_bmps()`, `write_file_dump()`, `read_file_firmware_feature_caps()`, `wcn36xx_debugfs_init()/exit()`.
- Dependencies/config: Built only under `CONFIG_WCN36XX_DEBUGFS`; depends on WCN core structs, PMC helpers, firmware capability helpers, debugfs.
- Integration role: Developer/operator interface layered on top of runtime WCN state and firmware messaging.
- Risks: User input parsing is minimal (`strsep`, `kstrtos32` on up to 5 args). BMPS debugfs writes iterate vif list and directly trigger power-save transitions. `firmware_feat_caps` file is created with write-only mode `0200` even though only `.read` exists, which looks inconsistent.
- Study notes: `ADD_FILE` macro stores dentry handles in `wcn->dfs` for cleanup.

# Research: sources/bpf-next/drivers/net/wireless/broadcom/Makefile

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/Makefile`
- **Purpose:** Top-level Broadcom wireless build aggregation.
- **Important symbols/config:** `CONFIG_B43` builds `b43/`, `CONFIG_B43LEGACY` builds `b43legacy/`, and both `CONFIG_BRCMFMAC` and `CONFIG_BRCMSMAC` route into `brcm80211/`.
- **Integration role:** Selects subdirectories, leaving each subtree to define its own final objects.
- **Dependencies:** Standard kernel kbuild `obj-*` expansion.
- **Risks:** None beyond normal config/build selection.
- **Study notes:** Useful for confirming that `b43` is a standalone submodule within the vendor tree.

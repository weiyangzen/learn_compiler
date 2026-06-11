# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/Makefile

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/Makefile`
- Purpose: build entrypoint for `brcm80211` subdrivers.
- Important symbols/config: `subdir-ccflags-$(CONFIG_BRCMDBG) += -DDEBUG`; object selection for `brcmutil/`, `brcmfmac/`, and `brcmsmac/`.
- Dependencies/integration: maps Kconfig symbols to subdirectory builds.
- Risks: debug behavior is compile-time, not runtime; changing `CONFIG_BRCMDBG` materially changes code paths that are conditionally compiled elsewhere.
- Study notes: useful for understanding which tree pieces are in scope for a given kernel config.

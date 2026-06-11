# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs.h`
Provides the DFS PHY-error processing interface with conditional compilation based on `CONFIG_ATH9K_DFS_CERTIFIED`. Its purpose is to expose a single call site API while compiling to an empty inline when certified DFS support is absent. Study note: this header deliberately hides implementation detail; the meaningful contract is that callers can always invoke the helper without sprinkling config guards.

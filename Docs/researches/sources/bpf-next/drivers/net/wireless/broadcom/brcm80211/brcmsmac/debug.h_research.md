# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/debug.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/debug.h`
- Purpose: public declarations and macros for `brcmsmac` logging and debugfs helpers.
- Important symbols/config: `__brcms_info/warn/err/crit`, optional `__brcms_dbg`, and convenience macros `brcms_dbg_*`, `brcms_info`, `brcms_err`, etc.
- Dependencies/integration: callers pass a BCMA core pointer; macros route through `&(core)->dev`; debug tracing availability depends on `CONFIG_BRCMDBG` or `CONFIG_BRCM_TRACING`.
- Risks: comment explicitly warns these macros are unsafe before `brcms_c_attach()` completes because they assume initialized driver state.
- Study notes: important to understand the distinction between always-available severity wrappers and conditionally compiled debug-level wrappers.

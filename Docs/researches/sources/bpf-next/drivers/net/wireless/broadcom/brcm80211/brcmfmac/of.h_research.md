# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.h

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.h`
- Purpose: compile-time wrapper around the DT probe helper.
- Important symbols: `brcmf_of_probe()` declaration when `CONFIG_OF` is enabled, and a stub returning `0` otherwise.
- Dependencies/integration: lets callers stay unconditional while the build toggles DT support.
- Risks/study notes: the stub means non-DT builds silently skip all platform parsing; useful when tracing why board metadata is absent.

# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.h

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.h`
- Purpose: public declarations for the BCDC protocol backend.
- Important symbols/config: attach/detach prototypes, TX flow/block completion hooks, `drvr_to_fws()`, and CONFIG-gated no-op stubs when `CONFIG_BRCMFMAC_PROTO_BCDC` is disabled.
- Dependencies/integration: included by common proto/bus code.
- Risks: callers relying on side effects must account for stubbed builds.
- Study notes: the compile-time stubs mirror the Kconfig protocol-selection model.

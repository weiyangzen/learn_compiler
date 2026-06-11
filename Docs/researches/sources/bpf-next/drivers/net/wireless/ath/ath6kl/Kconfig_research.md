# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/Kconfig

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/Kconfig`
- Purpose: Kconfig surface for ath6kl core and bus-specific drivers plus optional debugging/tracing/regdomain features.
- Important symbols/configuration: `ATH6KL` is the core tristate; `ATH6KL_SDIO` and `ATH6KL_USB` layer bus drivers on top; `ATH6KL_DEBUG` enables debug/debugfs support; `ATH6KL_TRACING` depends on `EVENT_TRACING`; `ATH6KL_REGDOMAIN` depends on `CFG80211_CERTIFICATION_ONUS`.
- Dependencies: Linux wireless config stack (`CFG80211`), MMC/USB, tracing, and regulatory certification gating.
- Integration role: controls which objects the ath6kl Makefile builds and which runtime capabilities are compiled in.
- Risks: regdomain override is deliberately guarded because it can alter firmware regulatory behavior; tracing/debug options add observability but also code/data surface.
- Study notes: the help text makes supported silicon boundaries explicit: AR6003/AR6004 only, not AR6001/AR6002.

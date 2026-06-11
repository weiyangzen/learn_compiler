# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/Kconfig

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/Kconfig`
- Purpose: Kconfig entry points for the thinfirm variant of Libertas and its USB transport.
- Key symbols/configuration: `LIBERTAS_THINFIRM`, `LIBERTAS_THINFIRM_DEBUG`, and `LIBERTAS_THINFIRM_USB`; `LIBERTAS_THINFIRM` depends on `MAC80211` and selects `FW_LOADER`.
- Dependencies/integration: controls whether the `libertas_tf` objects and USB transport are built; debug output in `deb_defs.h` is gated by `CONFIG_LIBERTAS_THINFIRM_DEBUG`.
- Risks/study notes: thinfirm is a distinct stack from classic Libertas, so enabling it does not imply reuse of cfg80211/netdev behavior from the non-thinfirm code shown above.

# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/cfg.h

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/cfg.h`
- Purpose: public interface for cfg80211-related Libertas helpers.
- Important symbols: allocation/registration/free (`lbs_cfg_alloc`, `lbs_cfg_register`, `lbs_cfg_free`), scan lifecycle (`lbs_scan_done`, `lbs_scan_deinit`), disconnect/mic-failure notification helpers.
- Integration role: used by other Libertas modules to hook cfg80211 lifecycle and event reporting.
- Risks: minimal; this is a thin declaration header.

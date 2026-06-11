# Research: sources/bpf-next/net/wireless/of.c

Source group: `group-004155-5d3a60f28920`
Grouped report: `Docs/researches/groups/group-004155-5d3a60f28920_research.md`

## `sources/bpf-next/net/wireless/of.c`
Purpose: reads device-tree frequency constraints and disables unsupported channels on a wiphy accordingly.

Important symbols/configuration:
- `wiphy_read_of_freq_limits()`: looks up `ieee80211-freq-limit` on the device node, parses it as `(start_khz, end_khz)` pairs, validates each range, and applies limits.
- `wiphy_freq_limits_valid_chan()`: tests whether a channel’s 20 MHz bandwidth fits any supplied range.
- `wiphy_freq_limits_apply()`: walks all bands/channels and sets `IEEE80211_CHAN_DISABLED` on channels outside DT limits.
- Exported via `EXPORT_SYMBOL`, so drivers can call it during setup.

Dependencies:
- Depends on OF/device-tree APIs, cfg80211 channel/range helpers, and `core.h`.
- Uses `cfg80211_does_bw_fit_range()` for policy rather than duplicating bandwidth math.

Integration role:
- Early hardware/platform filtering layer before broader regulatory handling.
- Complements regulatory logic: DT can permanently narrow what a platform may use even if regdb would otherwise allow a channel.

Risks:
- Only checks 20 MHz fit; if a platform intended narrower/wider semantics, this code does not model that.
- Misformatted DT property disables the whole limit parse and logs an error.
- It irreversibly marks channels disabled in-place for the current wiphy state.

Study notes:
- Useful when distinguishing board-level RF restrictions from country/regdb restrictions.
- The code is conservative: any invalid property element aborts parsing and reports failure.

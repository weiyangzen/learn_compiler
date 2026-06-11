# Research: sources/bpf-next/net/batman-adv/log.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/log.h`
- Purpose: debug-level definitions and logging macros for debug trace, info, and error output.
- Important symbols/config: `enum batadv_dbg_level`, `batadv_dbg`, `batadv_dbg_ratelimited`, `batadv_info`, `batadv_err`, and feature-gated `batadv_debug_log_setup/cleanup`.
- Dependencies/integration: ties `bat_priv->log_level` to trace output and also mirrors important messages to kernel log via `pr_info/pr_err`.
- Risks/study notes: when `CONFIG_BATMAN_ADV_DEBUG` is off, debug macros compile away; `batadv_info/err` still evaluate `netdev_priv()` and emit kernel log entries.

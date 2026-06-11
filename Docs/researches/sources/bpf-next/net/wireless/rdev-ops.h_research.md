# Research: sources/bpf-next/net/wireless/rdev-ops.h

Source group: `group-004155-5d3a60f28920`
Grouped report: `Docs/researches/groups/group-004155-5d3a60f28920_research.md`

## `sources/bpf-next/net/wireless/rdev-ops.h`
Purpose: inline wrapper layer around `cfg80211_ops`, adding tracing, light argument checks/defaulting, and a stable internal call surface for cfg80211 core code.

Important symbols/configuration:
- Hundreds of `rdev_*` wrappers mirror driver ops, e.g. `rdev_scan`, `rdev_connect`, `rdev_join_ocb`, `rdev_start_pmsr`, `rdev_abort_pmsr`, `rdev_get_channel`, `rdev_set_hw_timestamp`, `rdev_assoc_ml_reconf`.
- Optional-op wrappers commonly default to `-EOPNOTSUPP` or no-op, e.g. `rdev_set_qos_map`, `rdev_start_radar_detection`, `rdev_set_pmk`.
- Trace hooks follow a common pattern: `trace_rdev_*` before op call, `trace_rdev_return_*` after.

Dependencies:
- Depends on `net/cfg80211.h`, `core.h`, and `trace.h`.
- Every wrapper assumes the corresponding function pointer signature in `rdev->ops`.

Integration role:
- Central indirection layer used throughout `net/wireless` instead of calling `rdev->ops` directly.
- Standardizes tracing and error semantics, making driver behavior visible to ftrace/tracepoints.
- Encapsulates small policy checks, e.g. `rdev_scan()` rejects inconsistent SSID count/pointer combinations.

Risks:
- This header is effectively infrastructure ABI inside cfg80211; wrappers must exactly match driver op expectations.
- A few wrappers encode subtle defaults or fallbacks that can affect behavior if copied incorrectly elsewhere.
- Because this is header-only inline code, mistakes fan out widely at compile time.

Study notes:
- Treat it as a map of all cfg80211 driver capabilities.
- When studying a feature, find its `rdev_*` wrapper here, then locate callers and the underlying `cfg80211_ops` implementation in drivers.

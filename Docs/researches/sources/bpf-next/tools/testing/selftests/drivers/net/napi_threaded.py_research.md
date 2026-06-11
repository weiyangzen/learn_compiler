# Research: sources/bpf-next/tools/testing/selftests/drivers/net/napi_threaded.py

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/napi_threaded.py`
- Purpose: tests persistence and restoration of threaded NAPI state across queue-count changes.
- Important symbols/config: direct sysfs writes to `/sys/class/net/<if>/threaded`, netlink family `NetdevFamily().napi_get/napi_set`, queue changes via `ethtool -L`.
- Integration role: verifies both device-level threaded defaults and per-NAPI overrides survive queue destruction/recreation.
- Dependencies: `lib.py`, `ethtool`, sysfs threaded knob, netlink NAPI API support.
- Risks: assumes at least two NAPI instances and combined queues >= 2; queue reconfiguration may be driver-limited; test depends on stable NAPI IDs surviving transitions.
- Study notes: `_setup_deferred_cleanup()` is the key fixture helper; the assertions distinguish persistent config (`threaded`) from runtime thread PID presence.

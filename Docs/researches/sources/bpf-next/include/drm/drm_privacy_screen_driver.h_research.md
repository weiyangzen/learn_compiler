# Research: sources/bpf-next/include/drm/drm_privacy_screen_driver.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_privacy_screen_driver.h`
Purpose: provider-side privacy-screen class API. Important symbols: `drm_privacy_screen_ops` (`set_sw_state`, `get_hw_state`), `drm_privacy_screen` with embedded `struct device`, lock, notifier head, software/hardware state, and `drvdata`, plus register/unregister/notifier-chain helpers. Dependencies: device core, list/mutex, blocking notifier, connector privacy-screen status enums. Integration role: drivers expose hardware privacy screens through this struct and ops so consumers/sysfs can control them; risks are lock discipline, keeping `sw_state` and `hw_state` coherent, and unregistering safely by nulling `ops`. Study notes: the comments make clear that state mutation is provider-owned, not core-owned.

# Research: sources/bpf-next/net/ethtool/coalesce.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/coalesce.c`
Purpose: netlink GET/SET handler for interrupt coalescing, including classic ethtool coalesce fields, newer kernel-only coalesce fields, and optional DIM moderation profiles. Important symbols: `coalesce_prepare_data()`, `coalesce_fill_reply()`, `ethnl_set_coalesce_validate()`, `ethnl_set_coalesce()`, `__ethnl_set_coalesce()`, `ethnl_update_profile()`, and the compile-time `__CHECK_SUPPORTED_OFFSET()` assertions that tie attribute numbers to driver bitmasks. Dependencies/integration: relies on `supported_coalesce_params`, driver `get_coalesce`/`set_coalesce`, DIM profile structures under RCU, and generic attribute update helpers from `netlink.h`. Risks/study notes: set may call the driver twice when both mode bits and numeric parameters change, to avoid driver-side resets dropping user input; profile mutation happens by RCU pointer replacement before `set_coalesce()` returns, so failure handling there deserves scrutiny for consistency.

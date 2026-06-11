# Research: sources/bpf-next/include/linux/dm-kcopyd.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dm-kcopyd.h`
Purpose: asynchronous block copying/zeroing helper for device-mapper. It exposes client creation, throttling support, copy/zero submission, and callback marshalling through the kcopyd thread.

Important symbols: `DM_KCOPYD_MAX_REGIONS`, flags `DM_KCOPYD_IGNORE_ERROR` and `DM_KCOPYD_WRITE_SEQ`, `struct dm_kcopyd_throttle`, `DECLARE_DM_KCOPYD_THROTTLE_WITH_MODULE_PARM`, `dm_kcopyd_client_create()/destroy()/flush()`, `dm_kcopyd_copy()`, callback helpers, and `dm_kcopyd_zero()`. Dependencies include `dm-io.h` for region definitions.

Integration role: higher-level DM targets hand off replication/migration style copies to a central service with optional shared throttling. Risks: async completion reports split read vs per-destination write errors, module-parameter throttle macros create global-ish mutable state, and the callback preparation path must not be used in interrupt context.

Study notes: the callback helper pair is a small but important pattern for deferring completion work safely into kcopyd context.

# Research: sources/bpf-next/drivers/md/dm-path-selector.h

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-path-selector.h`
- Purpose: public selector API for multipath path-selection plugins.
- Important symbols: `struct path_selector`, `struct path_selector_type`, `DM_PS_USE_HR_TIMER`, and callback table for constructor/destructor, path add/select/fail/reinstate, status, and optional start/end I/O accounting hooks.
- Dependencies/integration: consumed by `dm-mpath.c`; `status()` must serve both table and info formats; `start_io/end_io` integrate with high-resolution timing when requested.
- Risks/study notes: this header defines the extension ABI. When reading selector implementations elsewhere, map them back to these callbacks and the `table_args/info_args/features` metadata here.

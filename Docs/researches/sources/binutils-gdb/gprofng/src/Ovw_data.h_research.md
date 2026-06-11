# Research: sources/binutils-gdb/gprofng/src/Ovw_data.h

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/Ovw_data.h`
Declares the overview data container and the `Ovw_item` record layout. `OVW_LMS_STORAGE` fixes the display order of CPU/runtime states, while each `Ovw_item` stores per-bucket `Value`s, totals, timestamps, LWP aggregates, labels, and the value tag.

This header is a compact schema for timeline visualization data. Study note: the inline `size()`/`fetch()` APIs expose the class mostly as a read-only collection once constructed.

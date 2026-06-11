# Research: sources/bpf-next/include/media/media-device.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/media-device.h`
Purpose: core media-controller device definition and registration API. Major content includes `struct media_device`, `media_device_ops`, entity-notify support, registration/unregistration helpers, iteration macros, bus-specific init helpers, and config-disabled stubs.  
Dependencies/integration: central integration point tying entities, links, interfaces, devnodes, requests, graph locking, and debugfs together. Risk/study note: lifetime/locking contracts are heavily documented here; many APIs require prior initialization and/or `graph_mutex` discipline.

# Research: sources/bpf-next/include/drm/drm_privacy_screen_consumer.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_privacy_screen_consumer.h`
Purpose: consumer-side API for privacy screens associated with DRM connectors. Important symbols: get/put, software-state set/get, notifier registration, and disabled-config stubs under `!CONFIG_DRM_PRIVACY_SCREEN`. Dependencies: generic devices, `drm_connector` privacy-screen status enum, notifier blocks. Integration role: lets panel/connector-side code bind to a privacy-screen provider and observe state changes; risks are handling `ERR_PTR(-ENODEV)` correctly and not assuming provider availability. Study notes: this is the consumer half; state semantics live in the connector property definitions and provider header.

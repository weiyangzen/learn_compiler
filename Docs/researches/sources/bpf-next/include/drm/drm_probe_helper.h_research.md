# Research: sources/bpf-next/include/drm/drm_probe_helper.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_probe_helper.h`
Purpose: connector probing and hotplug/poll helper declarations. Important symbols: connector mode probing/detection helpers, KMS helper poll init/fini/enable/disable/reschedule APIs, HPD event helpers, and fixed-mode convenience helpers. Dependencies: DRM connector/CRTC/device/mode types and modeset acquire context. Integration role: these helpers sit between connector drivers and KMS hotplug/mode enumeration flows; risks are calling detect/probe helpers without correct modeset locking context and mixing poll/HPD paths incorrectly. Study notes: follow these into connector helper implementations to understand mode list population.

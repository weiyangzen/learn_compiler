# Research: sources/bpf-next/include/drm/bridge/aux-bridge.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/drm/bridge/aux-bridge.h`
Auxiliary bridge registration helpers for DRM DP HPD/AUX bridging, with config-gated real APIs or benign stubs. Important functions are `drm_aux_bridge_register()`, DP HPD bridge allocation/add/register, and HPD status notification. Integration role is optional bridge-device plumbing; risks are feature-detection and callers accidentally treating stub success as a fully functional bridge.

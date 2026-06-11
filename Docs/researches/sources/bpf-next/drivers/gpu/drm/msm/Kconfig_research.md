# Research: sources/bpf-next/drivers/gpu/drm/msm/Kconfig

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/Kconfig`
Purpose: configuration surface for the Qualcomm MSM DRM stack, spanning GPU, KMS, display blocks, and PHYs. Important symbols/config: `DRM_MSM` core deps/selects, expert options like `DRM_MSM_GPU_SUDO` and `DRM_MSM_VALIDATE_XML`, KMS/display booleans (`MDP4`, `MDP5`, `DPU`, `DP`, `DSI`, `HDMI`, PHY variants), and `DRM_MSM_KMS_FBDEV`. Dependencies/integration: directly controls which subdirectories in `Makefile` are compiled and which helper subsystems are selected. Risks/study notes: `GPU_SUDO` is explicitly privileged/debug-only; XML validation requires Python+lxml at build time; most display support is composed through def_bool glue options rather than a single switch.

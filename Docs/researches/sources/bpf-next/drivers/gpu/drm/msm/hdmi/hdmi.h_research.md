# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi.h

Source group: `group-001719-355686994479`
Grouped report: `Docs/researches/groups/group-001719-355686994479_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi.h`
- Purpose: shared HDMI core header defining the main `hdmi`, `hdmi_phy`, bridge, audio, and platform-config structures plus cross-file helper/API declarations.
- Important symbols: `struct hdmi` aggregates DRM state, MMIO, regulators/clocks, GPIO HPD, PHY handle, I2C, connector/bridge objects, workqueue, HDCP controller, and register lock; `struct hdmi_phy_cfg` declares per-PHY powerup/powerdown and resource lists; inline `hdmi_write/read` and `hdmi_phy_write/read` wrap MMIO access.
- Dependencies/configuration: includes Linux I2C/clock/regulator/GPIO/HDMI headers and DRM bridge types; conditionally exposes HDMI PLL init helpers under `CONFIG_COMMON_CLK`; HDCP APIs are stubbed when `CONFIG_DRM_MSM_HDMI_HDCP` is off.
- Integration role: acts as the ABI between HDMI core, bridge, audio, PHY, I2C, and HDCP implementation files.
- Risks: `struct hdmi` has multiple state fields protected by different primitives (`state_mutex`, `reg_lock`), so callers must follow the intended locking discipline; `struct hdmi_phy.cfg` is non-const in the live object even though exported cfgs are static.
- Study notes: the comment on `reg_lock` identifies exactly which registers are shared across concurrent execution paths; this header is the quickest map of subsystem boundaries.

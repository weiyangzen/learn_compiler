# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c`
- Purpose: low-level MMIO register programming layer for Analogix DP IP, including reset, interrupt setup, link setup, AUX transfer, video config, and PSR packet send.
- Important symbols/configuration: `analogix_dp_init_analog_param()`, `analogix_dp_set_analog_power_down()`, `analogix_dp_init_aux()`, `analogix_dp_transfer()`, `analogix_dp_send_psr_spd()`, and many per-register read/modify/write helpers.
- Dependencies: raw MMIO (`readl/writel`), polling helpers, PHY API, DRM DP helpers, and constants from `analogix_dp_reg.h`.
- Integration role: all hardware-facing operations in `analogix_dp_core.c` delegate here.
- Risks: `analogix_dp_set_link_bandwidth()` only writes the hardware link-rate register for 1.62 and 2.7 codes even though the core accepts 5.4, so DP 1.2 operation may depend on PHY-side behavior; AUX errors are mostly collapsed to `-EREMOTEIO` after reinitializing AUX; PSR uses vendor-specific magic packet bytes.
- Study notes: Rockchip-specific behavior is embedded in many helpers; AUX transactions are manually serialized in hardware registers rather than through the generic DRM AUX helpers.

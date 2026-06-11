# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_mic.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_mic.c`
- DRM bridge driver for the MIC block on Exynos5433: programs timing/image-size/output registers from a `videomode`, switches sysreg muxing between RGB and i80 paths, and power-manages the block around bridge `pre_enable`/`post_disable`.
- Key symbols are `struct exynos_mic`, `mic_set_path()`, `mic_sw_reset()`, `mic_mode_set()`, `mic_pre_enable()`, and `exynos_mic_bind()`; integration depends on `to_exynos_crtc(bridge->encoder->crtc)->i80_mode` and on locating the LCD encoder whose `possible_crtcs` matches the LCD CRTC.
- Risks/study notes: `exynos_mic_bind()` uses strict equality on `possible_crtcs`, so encoders with broader masks would be skipped; if `mic_pre_enable()` fails after `mic_set_path(mic, 1)`, the error path only drops runtime PM and does not explicitly clear the mux; study it with the FIMD/i80 command-mode path and bridge attachment order.

# Research: sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_crtc.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_crtc.c`
- Purpose: CRTC implementation for Atmel HLCDC/XLCDC, including mode programming, enable/disable sequencing, vblank/event handling, and output-format selection.
- Important symbols: custom `struct atmel_hlcdc_crtc_state` adds `output_mode` and `dpi`; `atmel_hlcdc_crtc_mode_set_nofb()` programs timing/clock divider registers; `atmel_hlcdc_crtc_select_output_mode()` intersects or unions connector bus-format capabilities; atomic hooks manage runtime PM and page-flip events.
- Dependencies: regmap/clk/PM/pinctrl APIs, videomode helpers, DRM atomic helpers, and plane-side helpers `atmel_hlcdc_plane_prepare_disc_area()` / `_prepare_ahb_routing()`.
- Integration role: central coordinator between connectors/encoders, planes, and HLCDC hardware timing/output-mode registers.
- Risks: clock-divider heuristic is hardware-specific and silent on approximation error; several PM calls ignore return values beyond initial `get_sync`; output-format resolution depends on connector-provided bus formats and can fail with `-EINVAL` when no common format exists.
- Study notes: XLCDC differs materially from HLCDC in mode bits and DPI handling; the file abstracts that via `dc->desc->is_xlcdc`.

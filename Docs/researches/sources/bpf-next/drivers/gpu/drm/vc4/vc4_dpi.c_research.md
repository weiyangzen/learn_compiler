# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_dpi.c

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_dpi.c`
- **Purpose:** Implements the DPI encoder block for parallel display output, including bus-format selection, sync polarity programming, clock management, bridge attachment, and component bind.
- **Important symbols/config:** `DPI_C` bitfields define pixel order, output format, sync inversion/disable, and enable. `vc4_dpi_encoder_enable()` derives the control word from connector `display_info.bus_formats` and `bus_flags`, then sets the pixel clock to `mode->clock * 1000`.
- **Dependencies:** DRM encoder/bridge APIs, connector enumeration for bus format lookup, `devm_clk_get()` for `core` and `pixel` clocks, and VC4 debugfs/register helpers.
- **Integration role:** Presents as `VC4_ENCODER_TYPE_DPI`; once attached to a bridge/panel from DT, it becomes a legal sink for PixelValve outputs selected in `vc4_crtc.c`.
- **Risks:** Assumes the first connector bus format represents the whole bridge chain. Unsupported bus formats only log errors and keep defaults. Interlace is explicitly rejected in `mode_valid()`.
- **Study notes:** The key path is `vc4_dpi_bind()` -> encoder init -> `vc4_dpi_init_bridge()`, then runtime behavior is almost entirely in `vc4_dpi_encoder_enable()`.

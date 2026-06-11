# Research: sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_crtc.c

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/aspeed/aspeed_gfx_crtc.c`
- Purpose: implements the ASPEED simple display pipe: mode programming, framebuffer base updates, and vblank enable/disable.
- Important symbols: `aspeed_gfx_set_pixel_fmt()`, `aspeed_gfx_crtc_mode_set_nofb()`, pipe callbacks in `aspeed_gfx_funcs`, and supported formats `XRGB8888`/`RGB565`.
- Dependencies/integration: depends on DMA GEM framebuffer helpers (`drm_fb_dma_get_gem_obj`) and `drm_simple_kms_helper`; register programming uses definitions from `aspeed_gfx.h`.
- Risks: only two pixel formats are supported; unsupported formats fail in `aspeed_gfx_set_pixel_fmt()`. `pipe_update` manually handles pending vblank events before programming `CRT_ADDR`, so ordering bugs would show up as event delivery issues.
- Study notes: mode timing is derived directly from `adjusted_mode`, but pixel clock changes are disabled under `#if 0`, so the driver assumes a fixed clock environment.

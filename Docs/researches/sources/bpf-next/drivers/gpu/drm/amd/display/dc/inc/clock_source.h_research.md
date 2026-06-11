# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/clock_source.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/clock_source.h`
- Declares the pixel-clock generation abstraction: spread-spectrum metadata, pixel clock request structures, PLL settings, and the `struct clock_source`/`clock_source_funcs` interface.
- Important symbols are `struct pixel_clk_params`, `struct pll_settings`, `struct calc_pll_clock_source[_init_data]`, and the vtable methods `program_pix_clk`, `get_pix_clk_dividers`, `get_pixel_clk_frequency_100hz`, `override_dp_pix_clk`. Bitfield flags in `struct pixel_clk_flags` control SS, blanking, programming mode, and YCbCr420 support.
- Integration/risk notes: tied to BIOS parser types and `dc_types.h`; used by resource mapping and stream enable flows through `pipe_ctx.clock_source` and `resource_pool.clock_sources`. Risks are unit mismatches (`100hz`, `kHz`, Hz), DP-specific special cases (`requested_sym_clk`, `dp_ref_clk`), and hardware-specific PLL limits hidden behind the abstraction.

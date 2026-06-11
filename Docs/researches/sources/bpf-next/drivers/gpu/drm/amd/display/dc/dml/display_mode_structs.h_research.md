# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_structs.h

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/display_mode_structs.h`
This file defines the shared data model for DML, explicitly framed as a VCS DPI/Verilog interface: SOC/IP bounding boxes, pipe/source/destination/output structs, clock tables, request-queue parameter blocks, register structs, and helper aggregates like `DmlPipe`, `Watermarks`, and `Latencies`. It is the structural backbone for every visible file in this group, with critical config surfaces in `_vcs_dpi_soc_bounding_box_st`, `_vcs_dpi_ip_params_st`, and `_vcs_dpi_display_e2e_pipe_params_st`. Risks are high because the schema is large, unit-heavy, and historically accreted: many booleans are `unsigned char`, several fields look duplicated or legacy-retained (`is_line_buffer_bpp_fixed` vs `IsLineBufferBppFixed`), and luma/chroma parallel fields make call-site consistency the main thing to study first.

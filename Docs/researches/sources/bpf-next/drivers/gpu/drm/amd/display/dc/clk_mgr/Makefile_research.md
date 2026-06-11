# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/Makefile

Source group: `group-001380-161ff06f0983`
Grouped report: `Docs/researches/groups/group-001380-161ff06f0983_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/Makefile`
Build manifest for the display clock-manager subtree. It appends common `clk_mgr.o`, then DCE-family object sets unconditionally, and DCN-family object sets only under `CONFIG_DRM_AMD_DC_FP`; the naming shows the directory-to-ASIC-family partitioning (`dce100`, `dce110`, `dce112`, `dce120`, `dcn10`...`dcn42`). Integration-wise this is the source-of-truth for which clock-manager implementations participate in the AMD display build, so mismatches here directly change platform coverage.

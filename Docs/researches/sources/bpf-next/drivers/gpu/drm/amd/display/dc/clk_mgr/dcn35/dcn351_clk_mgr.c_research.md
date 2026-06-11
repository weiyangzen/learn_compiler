# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn351_clk_mgr.c

Source group: `group-001382-3db8d7ace8e9`
Grouped report: `Docs/researches/groups/group-001382-3db8d7ace8e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn351_clk_mgr.c`
- Purpose: DCN3.5.1 wrapper that swaps in revised register offsets/masks, then delegates construction to the generic DCN3.5 manager.
- Important symbols: `clk_mgr_regs_dcn351`, `clk_mgr_shift_dcn351`, `clk_mgr_mask_dcn351`, `dcn351_clk_mgr_construct`.
- Dependencies: `dcn35_clk_mgr.h`, register-list macros `CLK_REG_LIST_DCN35` / `CLK_COMMON_MASK_SH_LIST_DCN32`.
- Integration role: isolates 3.5.1 register-map differences while reusing almost all DCN3.5 behavior.
- Risks: correctness depends on the new register map matching the shared DCN3.5 logic assumptions; this file does not add any behavioral fixes, only remaps registers.
- Study notes: good example of AMD’s pattern for minor-IP revisions: override tables, then call shared constructor.

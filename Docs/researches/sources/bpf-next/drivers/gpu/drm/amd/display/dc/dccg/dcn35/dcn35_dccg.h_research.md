# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.h

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.h`
- Purpose: DCN3.5 register-list/mask metadata and public declarations for the expanded DCCG feature set.
- Important symbols: `DCCG_REG_LIST_DCN35()` extends DCN3.14 with `DPPCLK_CTRL`, additional gate-disable control registers, global FGCG control, and five `SYMCLKx_CLOCK_ENABLE` registers; `DCCG_MASK_SH_LIST_DCN35(mask_sh)` is the largest field map in this subset and covers FE/BE symclk, root gating, DPSTREAM block/root gating, DPP root gating, and FIFO error-detect fields.
- Dependencies: includes `dcn314/dcn314_dccg.h`, reflecting additive hardware growth.
- Integration role: provides the register abstraction needed by both legacy and “new” control styles in `dcn35_dccg.c`.
- Risks: the field-map is broad and duplicated in places, so maintenance errors are plausible. The header declares `dccg35_set_hdmistreamclk_root_clock_gating()` but the implementation is not present in the visible file set.
- Study notes: if you need to understand DCN3.5 clock topology, this header shows the hardware surface better than the `.c` file because it exposes all FE/BE/root-gate fields in one place.

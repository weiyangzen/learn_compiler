# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp_dscl.c

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp_dscl.c`
- Purpose: DCN1 scaler/DSCL and line-buffer programming. It selects scaling mode, computes line-buffer partitions, programs ratios/init phases, uploads filter coefficients, and manages DSCL memory power.
- Important symbols: `dpp1_dscl_get_dscl_mode`, `dpp1_dscl_calc_lb_num_partitions`, `dpp1_dscl_find_lb_memory_config`, `dpp1_dscl_set_manual_ratio_init`, `dpp1_dscl_set_scl_filter`, `dpp1_dscl_set_scaler_manual_scale`, and the local enums for `dscl_mode_sel` and `dscl_autocal_mode`.
- Dependencies: fixed-point helpers from `basics/conversion.h`; filter tables/functions such as `get_filter_8tap_64p`; the register abstraction from `dcn10_dpp.h` and `reg_helper.h`.
- Integration role: this is the actual scaler backend used by DCN1 and later generations (`dcn20`/`dcn201`) via function-pointer reuse.
- Study notes: coefficient programming uses a RAM-swap scheme via `SCL_COEF_RAM_SELECT`; manual scaling writes `u3d19` ratios and `u0d19` init fractions shifted left by 5; YCbCr formats use chroma-specific taps, filters, and black offsets.
- Risks: `memcmp(&dpp->scl_data, scl_data, sizeof(*scl_data))` assumes no problematic padding/uninitialized fields; line-buffer capacities and max partitions are mostly hardcoded; filter reload avoidance relies on pointer identity of coefficient tables.

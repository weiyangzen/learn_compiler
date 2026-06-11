# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp_cm.c

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp_cm.c`
- Purpose: DCN1 color-management implementation for gamut remap, input/output CSC, bias/scale, input gamma LUT, degamma LUT, regamma LUT, and HDR multiplier programming.
- Important symbols: `program_gamut_remap`, `read_gamut_remap`, `dpp1_cm_program_color_matrix`, `dpp1_program_input_csc`, `dpp1_set_degamma_pwl`, `dpp1_program_input_lut`, `dpp1_cm_program_regamma_lut`, and the two `*_get_*_reg_field` helpers that map transfer-function register fields into `xfer_func_reg`.
- Dependencies: `reg_helper.h` provides `REG_SET/GET/UPDATE`; `dcn10_cm_common.h` provides matrix and transfer-function helpers plus lookup tables like `find_color_matrix` and `dpp_input_csc_matrix`; `basics/conversion.h` provides fixed-point conversion helpers.
- Integration role: implements the function prototypes declared in `dcn10_dpp.h`; it is the DCN1 CM backend later reused in part by DCN2/DCN201 code.
- Double-buffering behavior is explicit: output CSC toggles between OCSC and COMB based on debug status index `9`; input CSC toggles between ICSC and COMA; degamma/regamma choose inactive RAM banks before switching modes.
- Risks: many magic status encodings are hardcoded (`9`, `10`, `4`, `5`); `dpp1_program_input_lut` is limited to 256-entry, 8-bpc input as noted in the comment; power-control polarity is easy to misread because `SHARED_MEM_PWR_DIS` is manipulated directly rather than through a clearer helper.

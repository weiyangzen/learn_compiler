# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.h

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.h`
- Purpose: DCN4.01 register catalog and object/type definitions for new cursor matrix, EASF, iSharp, and split alpha-LUT hardware.
- Important symbols: `TO_DCN401_DPP`, `DPP_REG_LIST_SH_MASK_DCN401_COMMON`, `DPP_REG_FIELD_LIST_DCN401`, `DPP_REG_VARIABLE_LIST_DCN401`, `struct dcn401_dpp_registers`, `struct dcn401_dpp`, `enum dcn401_dscl_mode_sel`.
- Dependencies: layers on `dcn20`, `dcn30`, and `dcn32` headers; consumed by both `dcn401_dpp_cm.c` and `dcn401_dpp_dscl.c`.
- Integration role: defines the register/member ABI required to program DCN4 cursor CSC, scaler enhancement, and iSharp blocks.
- Risks: enormous macro lists are hard to audit; visible duplicated fields like `GAMCOR_MEM_PWR_DIS`; naming mixes CM cursor registers and legacy cursor-top registers.
- Study notes: `ALPHA_2BIT_LUT01/23` split the 2-bit alpha LUT across two registers, unlike earlier generations.

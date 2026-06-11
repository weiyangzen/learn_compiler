# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_cm_common.h`
This header defines the register-description schema that lets the C helpers above stay block-agnostic: `xfer_func_reg`, `color_matrices_reg`, and the field-list macros that generate shift/mask members. It also publishes the CM helper APIs used by DPP/CM blocks in later code. Study note: the macros encode the hardware register contract, so any per-IP block integrating these helpers must populate matching register/field metadata exactly.

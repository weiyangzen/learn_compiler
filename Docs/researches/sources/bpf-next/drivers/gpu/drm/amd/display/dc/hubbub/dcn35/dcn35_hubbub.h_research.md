# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.h

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.h`
- Purpose: DCN35 register and API declaration header.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN35` is a large explicit register inventory covering urgency/stutter/pstate/usr/Z8, host VM, QoS force, CRB controls, and clocking. `HUBBUB_MASK_SH_LIST_DCN35` extends DCN32 masks with DCHVM fields, FGCG bit `DCHUBBUB_FGCG_REP_DIS`, Z8 banks, legacy deep-sleep mode, host VM QoS threshold, and commit-threshold fields.
- Dependencies: includes `dcn32/dcn32_hubbub.h` and publishes DCN35-specific init/read/program helpers.
- Integration role: provides the register map needed for the fuller DCN35 implementation and later reuse by DCN42-like variants.
- Risks/study notes: the register list visibly repeats some entries (`DCHUBBUB_COMPBUF_CTRL`, `COMPBUF_RESERVED_SPACE`, `DCHUBBUB_DEBUG_CTRL_0`, `DCHUBBUB_CLOCK_CNTL`), which is probably harmless macro duplication but worth checking if register-table generation assumes uniqueness.

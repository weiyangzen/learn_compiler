# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.h

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn32/dcn32_dpp.h`
- Purpose: small public interface for DCN3.2 DPP construction and SPL line-buffer partition calculation.
- Important symbols: `dpp32_construct`, `dscl32_spl_calc_lb_num_partitions`.
- Dependencies: includes both `dcn20_dpp.h` and `dcn30_dpp.h`, so DCN3.2 keeps using the `dcn3_dpp` register/shift/mask types defined for DCN3.0.
- Integration role: exposes the DCN3.2 entry points to the wider display core.
- Risks: no DCN3.2-specific register struct is introduced here, so compatibility relies on DCN3.0 register definitions staying valid.
- Study notes: this header confirms DCN3.2 is mostly a behavioral/vtable fork, not a new register abstraction layer.

# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_psr_regs.h

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_psr_regs.h`
- Purpose: register and bitfield map for PSR/PSR2/Panel Replay/ALPM MMIO programming across multiple display generations.
- Important symbols/config: `EDP_PSR_CTL`, `EDP_PSR2_CTL`, `EDP_PSR_STATUS`, `EDP_PSR2_STATUS`, `PSR2_MAN_TRK_CTL`, `PSR_EVENT`, `TRANS_PSR_IMR/IIR`, `TRANS_EXITLINE`, `ALPM_CTL*`, `PR_ALPM_CTL`, and Lunar Lake specific `LNL_SFF_CTL`/`LNL_CFF_CTL`.
- Dependencies and integration: consumed primarily by `intel_psr.c` and ALPM-related code to compose version-specific register writes with `REG_FIELD_PREP` helpers.
- Risks and study notes: several fields change meaning by generation or platform, for example shared bit positions in `EDP_PSR2_CTL` and fixed-versus-transcoder-relative register layout; study by grouping into control, status, IRQ, manual tracking, and ALPM blocks rather than reading top to bottom.

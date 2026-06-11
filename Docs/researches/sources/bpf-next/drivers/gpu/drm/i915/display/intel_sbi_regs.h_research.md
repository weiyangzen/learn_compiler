# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi_regs.h

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sbi_regs.h`
- Purpose: defines SBI transport registers plus a set of SBI target offsets/bitfields used for SSC and buffer-control programming.
- Important symbols/config: `SBI_ADDR`, `SBI_DATA`, `SBI_CTL_STAT`, ready/busy/response fields, destination and opcode encodings, plus target offsets such as `SBI_SSCDIVINTPHASE6`, `SBI_SSCCTL6`, `SBI_SSCAUXDIV6`, `SBI_DBUFF0`, and `SBI_GEN0`.
- Dependencies and integration: used directly by `intel_sbi.c` for transport and by higher-level SBI consumers for register-specific payload formatting.
- Risks and study notes: this file mixes transport-layer and target-register definitions; some macros use older shift/mask style rather than `REG_FIELD_PREP`, so callers must avoid double-shifting or mixing styles incorrectly.

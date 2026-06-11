# Research: sources/bpf-next/drivers/gpu/drm/tegra/gr2d.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/gr2d.h`
- Purpose: register indices for GR2D address-bearing registers and total register-space bound used by the firewall bitmap.
- Important symbols: `GR2D_*_BASE_ADDR` constants and `GR2D_NUM_REGS`.
- Dependencies/integration: consumed by `gr2d.c` to populate `addr_regs` and validate offsets by class.
- Risks/study notes: small header, but correctness is security-relevant because `gr2d_is_addr_reg()` trusts these offsets.

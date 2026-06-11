# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.h`
- Purpose: declarations for the fixed-VS/PE retimer DIO specialization.
- Important symbols: retimer lane mapping/programming helpers, `requires_fixed_vs_pe_retimer_dio_link_hwss`, and `get_dio_fixed_vs_pe_retimer_link_hwss`.
- Dependencies: includes `link_service.h` for core link types.
- Integration role: lets selection code detect this hardware path and obtain the specialized `link_hwss`.
- Risks: declares `dp_dio_fixed_vs_pe_retimer_get_lttpr_write_address`, but no implementation is visible in the provided subset.
- Study notes: the API surface is intentionally small; most functionality is still inherited from generic DIO HWSS.

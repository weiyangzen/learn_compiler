# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.h`
- Purpose: header for the HPO DP HWSS implementation.
- Important symbols: declarations for HPO stream setup, DP output, allocation updates, audio, capability check, and `get_hpo_dp_link_hwss`.
- Dependencies: includes `link_hwss.h` and `link_service.h`.
- Integration role: exposes the HPO-specific backend to selector code and to retimer specializations.
- Risks: `set_hpo_dp_hblank_min_symbol_width` is declared twice; harmless to C compilation but a maintenance smell.
- Study notes: unlike DIO headers, this interface includes HPO-only throttling and hblank-symbol programming helpers.

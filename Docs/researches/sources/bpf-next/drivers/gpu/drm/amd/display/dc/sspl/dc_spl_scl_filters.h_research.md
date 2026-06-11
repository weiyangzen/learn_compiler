# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.h

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.h`
- Purpose: minimal public header for normal scaler filter lookup.
- Important symbols: single export `spl_dscl_get_filter_coeffs_64p(int taps, struct spl_fixed31_32 ratio)`.
- Integration role: shared contract between scaler parameter generation and the static coefficient tables in `dc_spl_scl_filters.c`.
- Risks/study notes: like the EASF API, size/format of the returned table is implicit rather than encoded in the interface.

# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_afmt.c

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_afmt.c`
Purpose: HDMI/AFMT audio clock regeneration helper, returning N/CTS values for standard or arbitrary pixel clocks.

Important symbols/configuration:
- Precomputed table `amdgpu_afmt_predefined_acr[]` for common clocks.
- `amdgpu_afmt_calc_cts(clock, CTS, N, freq)` computes reduced and scaled ACR parameters using `gcd`.
- Public API `amdgpu_afmt_acr(uint32_t clock)` returns `struct amdgpu_afmt_acr`.

Dependencies/integration:
- Uses Linux `gcd` helper and HDMI-related includes.
- Declared in `amdgpu.h`; used by display/audio programming code that needs HDMI ACR values.

Risks:
- For odd clocks, computed values may be out of spec; the function explicitly warns when `N` is too small or too large.
- Integer math is deliberate and compact, but correctness depends on clock units matching the table/comments.

Study notes:
- Simple, self-contained utility.
- Good example of table-first, formula-fallback logic in display driver code.

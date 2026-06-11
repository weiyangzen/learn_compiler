# Research: sources/bpf-next/sound/hda/core/intel-nhlt.c

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/intel-nhlt.c`
- Purpose: ACPI NHLT table helpers for Intel audio: acquisition/release, DMIC geometry discovery, endpoint/type queries, SSP masks, SSP MCLK parsing, and endpoint-blob lookup.
- Important symbols: `intel_nhlt_init()/free()`, `intel_nhlt_get_dmic_geo()`, `intel_nhlt_has_endpoint_type()`, `intel_nhlt_ssp_endpoint_mask()`, `intel_nhlt_ssp_mclk_mask()`, `intel_nhlt_get_endpoint_blob()`, `intel_nhlt_ssp_device_type()`.
- Dependencies/config: Depends on ACPI NHLT layout structs and low-level buffer walking using endpoint `length` and format-config `size` fields; parses multiple SSP blob versions via fixed sizes/offsets.
- Integration role: Shared metadata service for higher-level Intel DSP config and machine-driver decisions, especially DMIC presence, SSP routing, and per-format vendor blobs.
- Risks: Table walking trusts embedded lengths/sizes after only minimal checks; malformed firmware can still produce `-EINVAL` or partial interpretation. `intel_nhlt_ssp_mclk_mask()` rejects anything other than exactly one MCLK bit.
- Study notes: The DMIC blob matcher intentionally ignores `vbps` for 32-bit DMIC formats because firmware tables disagree between 24 and 32 valid bits while the hardware format is effectively the same.

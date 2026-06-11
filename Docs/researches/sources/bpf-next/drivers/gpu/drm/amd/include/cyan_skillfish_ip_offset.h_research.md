# Research: sources/bpf-next/drivers/gpu/drm/amd/include/cyan_skillfish_ip_offset.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/cyan_skillfish_ip_offset.h`
- Purpose: static register-base map for the Cyan Skillfish ASIC family. It encodes per-IP, per-instance, per-segment base offsets both as typed `static const struct IP_BASE` objects and as preprocessor constants.
- Important symbols/configuration: `MAX_INSTANCE 6`, `MAX_SEGMENT 5`, `struct IP_BASE_INSTANCE`, `struct IP_BASE`, and tables/macros for blocks such as `ATHUB_BASE`, `CLK_BASE`, `GC_BASE`, `NBIO_BASE`, `UVD0_BASE`. Most blocks only populate `INST0`; `CLK_BASE` uses multiple instances; some IPs expose multiple segments within one instance.
- Dependencies/integration: header-only data with no includes; consumers are expected to include it from ASIC-specific register translation code and use the offsets to build MMIO addresses or to match discovery/IP-block metadata.
- Risks: data duplication is the main hazard. The struct initializers and the `*_BASE__INSTx_SEGy` macros must stay synchronized manually. Zero-filled unused instances/segments can be mistaken for valid address `0`. `MP0_BASE` and `MP1_BASE` both start at `0x00016000`, so callers must know semantic ownership, not rely on uniqueness.
- Study notes: this looks generated rather than hand-maintained. `DMU_BASE`, `NBIO_BASE`, and `GC_BASE` are the best examples of multi-segment IPs; `CLK_BASE` is the clearest example of true multi-instance population.

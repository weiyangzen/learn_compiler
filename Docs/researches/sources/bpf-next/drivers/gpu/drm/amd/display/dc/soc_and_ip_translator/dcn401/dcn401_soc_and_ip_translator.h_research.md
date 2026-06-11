# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.h

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/soc_and_ip_translator/dcn401/dcn401_soc_and_ip_translator.h`
- Purpose: public interface for the DCN4.01 translator and reusable helper routines.
- Important symbols: `dcn401_construct_soc_and_ip_translator`, `dcn401_get_soc_bb`, and the three update helpers for clk_mgr, VBIOS, and software policy.
- Dependencies: `core_types.h`, `dc.h`, `clk_mgr.h`, `soc_and_ip_translator.h`, and DML2 SoC parameter types.
- Integration role: exposes DCN401 behavior both to the generic factory and to higher revisions that reuse parts of the implementation.
- Risks: exporting the helper functions creates intentional cross-version coupling; later revisions can inherit DCN401 policy accidentally if reuse is not carefully audited.
- Study notes: DCN42 visibly reuses the VBIOS/software-policy helper layer from this header.

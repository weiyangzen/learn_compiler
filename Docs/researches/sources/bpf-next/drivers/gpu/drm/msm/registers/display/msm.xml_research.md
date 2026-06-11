# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/msm.xml

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/msm.xml`
- Purpose: Aggregator database for MSM/Snapdragon display hardware register descriptions.
- Important symbols/config: Minimal top-level `doc` plus imports for `mdp4.xml`, `mdp5.xml`, DSI PHY variants, `sfpb.xml`, `hdmi.xml`, and `edp.xml`; schema location here uses `rules-ng.xsd`, unlike most sibling files using `rules-fd.xsd`.
- Dependencies/integration: The file’s role is composition, not definition; it controls which sub-databases `gen_header.py` sees when pointed at the whole display register set.
- Risks/study notes: Import graph is the main study target; schema URL inconsistency versus the available `rules-fd.xsd` is notable and may matter only when validation is enabled.

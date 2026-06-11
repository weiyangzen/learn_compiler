# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/mdp_common.xml

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/mdp_common.xml`
- Purpose: Shared RNN register vocabulary for MDP4/MDP5-era display XMLs, centralizing enums and inline bitsets reused by multiple display register databases.
- Important symbols/config: Defines pixel/chroma enums (`mdp_chroma_samp_type`, `mdp_fetch_type`, `mdp_bpc`, `mdp_bpc_alpha`, `mdp_fetch_mode`), mixer/alpha/component enums, and packed helper bitsets `reg_wh`, `reg_xy`, `mdp_unpack_pattern`.
- Dependencies/integration: Imported by `mdp5.xml`; provides type names referenced in many bitfields there, so schema/generator correctness depends on these names existing before use.
- Risks/study notes: Small but foundational; any enum value drift here changes generated constants across multiple domains, so it is ABI-relevant for generated headers even though it contains no runtime code.

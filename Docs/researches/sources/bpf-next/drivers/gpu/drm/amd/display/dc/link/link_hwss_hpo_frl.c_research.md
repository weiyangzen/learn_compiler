# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_hwss_hpo_frl.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_hwss_hpo_frl.c`
- Purpose: small HWSS backend for HPO FRL stream-attribute setup.
- Important symbols: `setup_hpo_frl_stream_attribute`, `hpo_frl_link_hwss`, `can_use_hpo_frl_link_hwss`, `get_hpo_frl_link_hwss`.
- Dependencies: uses `hpo_frl_stream_encoder` and reuses virtual setup/reset callbacks from `virtual/virtual_link_hwss.h`.
- Integration role: covers an FRL-specific path where only stream attributes appear to need custom programming in this subset.
- Risks: very thin implementation; missing callbacks imply other sequencing must be handled elsewhere. Dependency path uses a different include namespace (`virtual/virtual_link_hwss.h`) than the local virtual HWSS files shown here.
- Study notes: the only substantive logic is counting ODM segments and passing FRL borrow parameters into `hdmi_frl_set_stream_attribute`.

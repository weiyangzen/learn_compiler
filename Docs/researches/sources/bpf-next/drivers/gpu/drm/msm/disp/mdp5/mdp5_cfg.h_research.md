# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.h

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.h`
- Purpose: Data model for MDP5 hardware configuration tables and config-handler API.
- Important symbols: block structs (`mdp5_sub_block`, `mdp5_lm_block`, `mdp5_pipe_block`, `mdp5_ctl_block`, `mdp5_smp_block`, `mdp5_intf_block`, `mdp5_perf_block`, `mdp5_cfg_hw`), limits (`MAX_CTL`, `MAX_BASES`, `MAX_SMP_BLOCKS`, `MAX_CLIENTS`), and `mdp5_cfg_intf_is_virtual()`.
- Dependencies/integration: Shared across the whole MDP5 stack; `extern const struct mdp5_cfg_hw *mdp5_cfg` is the global selected config consumed by other code.
- Risks: static array sizes cap supported hardware description width; many subsystems assume these limits match every shipped config table.
- Study notes: `mdp5_cfg_hw` is the canonical shape of an MDP5 target: block inventory plus performance factors and interface connectivity.

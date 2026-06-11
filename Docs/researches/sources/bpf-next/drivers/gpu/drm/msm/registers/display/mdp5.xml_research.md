# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/mdp5.xml

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/mdp5.xml`
- Purpose: RNN-style hardware register database for Qualcomm MDP5 display blocks; it describes register layouts, enums, arrays, and bitfields used to generate C/Python register definitions rather than implementing runtime logic directly.
- Important symbols/config: Defines core enums like `mdp5_intf_type`, `mdp5_pipe`, `mdp5_ctl_mode`, `mdp5_scale_filter`; top-level interrupt bitset `MDP5_IRQ`; reusable inline bitsets like `mdp5_smp_alloc`; large register arrays for `CTL`, `PIPE`, `LM`, `DSPP`, `PP`, `WB`, `INTF`, and `AD`, many keyed by dynamic `doffsets` expressions tied to `mdp5_cfg->...base[]`.
- Dependencies/integration: Imports `freedreno_copyright.xml` and `display/mdp_common.xml`; relies on shared types such as `reg_wh`, `reg_xy`, `mdp_mixer_stage_id`, `mdp_bpc`, `mdp_fetch_type`; consumed by `gen_header.py` and constrained by `rules-fd.xsd`.
- Risks/study notes: Multiple comments mark uncertainty (`TODO`, “not sure”, “check length/index”); `mdp5_format` is effectively unimplemented (`DUMMY` only); some array metadata looks irregular, e.g. `PIPE` has an enum listing more members than `length="10"` suggests, so generated indexing must be audited carefully.

# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/fdir.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/fdir.c`
- Purpose: VF-facing Flow Director control plane: validate virtchnl FDIR rules, translate them into `ice` flow/profile/filter programming, manage per-VF FDIR control VSI, and complete async add/delete via interrupt/timer context.
- Important symbols: `struct virtchnl_fdir_fltr_conf`; parse/validate helpers `ice_vc_fdir_parse_pattern`, `ice_vc_fdir_parse_action`, `ice_vc_validate_fdir_fltr`; profile management (`ice_vc_fdir_alloc_prof`, `ice_vc_fdir_write_flow_prof`, `ice_vc_fdir_rem_prof`); async context handling (`ice_vc_fdir_set_irq_ctx`, `ice_vc_fdir_irq_handler`, `ice_flush_fdir_ctx`); public entrypoints `ice_vc_add_fdir_fltr`, `ice_vc_del_fdir_fltr`, `ice_vf_fdir_init`, `ice_vf_fdir_exit`.
- Dependencies: VF library/private helpers, parser library for raw/binary FDIR profiles, `ice_flow_*` profile APIs, filter programming helpers, timers, IDR/list management, and virtchnl protocol/action structures.
- Integration role: this is the virtualization-specific FDIR subsystem. It turns VF requests into both software bookkeeping and hardware programming, using a dedicated control VSI for FDIR programming feedback.
- Risks: state management is complex: per-VF rule list, IDR IDs, parser profiles, hardware profiles, async IRQ/timer completion, and counter cleanup all must stay consistent. Add/delete completion is asynchronous and failure recovery is split across timer/IRQ/service-task paths. Several paths allocate with `devm_kzalloc` for objects that are logically per-rule and manually freed, which deserves attention.
- Study notes: separate two modes while reading: normal structured-rule flow and raw/parser-backed flow. Also follow the async lifecycle: queue request -> set `ctx_irq` + timer -> program control VSI -> IRQ or timeout populates `ctx_done` -> service task calls `ice_flush_fdir_ctx`.

# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/rss.h

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/rss.h`
- Purpose: minimal public header for virtchnl RSS handlers in the `ice/virt` area.
- Important symbols: declares the VF mailbox RSS entrypoints `ice_vc_handle_rss_cfg`, `ice_vc_config_rss_key`, `ice_vc_config_rss_lut`, `ice_vc_config_rss_hfunc`, `ice_vc_get_rss_hashcfg`, and `ice_vc_set_rss_hashcfg`.
- Dependencies: only forward-declares `struct ice_vf`; callers must include other ICE headers for full type definitions and opcode dispatch infrastructure.
- Integration role: provides the interface consumed by `virtchnl.c` op tables so RSS support can stay split into its own compilation unit.
- Risks: no local validation or documentation beyond prototypes, so call contracts live in `rss.c`.
- Study notes: this file is only useful as a map of externally visible RSS mailbox handlers.

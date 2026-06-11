# Research: sources/bpf-next/net/xfrm/xfrm_output.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_output.c`
- Purpose: core outbound XFRM encapsulation pipeline, covering transport/tunnel/BEET/IPTFS header preparation, replay/lifetime updates, software and hardware-offload paths, GSO handling, and PMTU/error signaling.
- Important symbols: space prep `xfrm_skb_check_space`; mode-specific builders `xfrm4_transport_output`, `xfrm6_transport_output`, `xfrm4_tunnel_encap_add`, `xfrm6_tunnel_encap_add`, BEET helpers, `xfrm_outer_mode_output`; state machine `xfrm_output_one`, `xfrm_output_resume`, `xfrm_output`; PMTU helpers `xfrm4_tunnel_check_size`, `xfrm6_tunnel_check_size`, `xfrm_local_error`.
- Dependencies: depends on `xfrm_inout.h`, transform type callbacks `x->type->output`, mode callbacks `x->mode_cbs->prepare_output`, offload helpers in `xfrm_device.c`, netfilter hooks, and dst stacking.
- Integration role: this is the main egress engine. It prepares outer headers, updates state/replay counters, invokes transform-specific encryption/authentication, then unwinds one dst/xfrm layer at a time until normal routing/output resumes.
- Risks: control flow spans software crypto, async `-EINPROGRESS`, direct packet offload, GSO segmentation, and nested XFRM dst chains. Header pointer movement is mode/family specific and easy to misunderstand.
- Study notes: pair `xfrm_output` with `xfrm_output_one` for the full story. `xfrm_output` decides offload/GSO/checksum strategy; `xfrm_output_one` performs per-SA encapsulation and dst popping.

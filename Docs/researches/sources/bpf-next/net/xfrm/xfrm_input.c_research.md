# Research: sources/bpf-next/net/xfrm/xfrm_input.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_input.c`
- Purpose: core inbound XFRM pipeline handling SA lookup, replay checking, crypto completion, tunnel/transport decapsulation, GRO reinjection, and per-CPU transition queues.
- Important symbols: AF-info registry `xfrm_input_register_afinfo`/`unregister`; `secpath_set`; `xfrm_parse_spi`; decap helpers for BEET/tunnel/transport; `xfrm_input`; async resume `xfrm_input_resume`; transition queue helpers `xfrm_trans_queue_net`/`xfrm_trans_queue`; init `xfrm_input_init`.
- Dependencies: depends on `xfrm_state` lookup/replay/expire helpers, AF-specific callbacks, GRO cells, tunnel helpers, skb extensions, and optional offload status in `xfrm_offload`.
- Integration role: this is the main receive-side state machine. It identifies matching SAs, runs transform-specific `input`, updates lifetime/replay state, removes outer encapsulation, and hands the resulting packet either to GRO or AF-specific transport finish.
- Risks: `xfrm_input` is a dense multi-stage state machine with async restart modes (`encap_type -1/-2`), offload shortcuts, and nested SA processing; error paths must manage `dev_hold/dev_put`, secpath lifetime, and lock state precisely.
- Study notes: follow the control labels `process`, `resume`, `resume_decapped`, and the distinction between tunnel-mode decap versus transport-mode finish to understand the receive pipeline.

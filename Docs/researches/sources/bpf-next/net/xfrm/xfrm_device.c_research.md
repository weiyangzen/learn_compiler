# Research: sources/bpf-next/net/xfrm/xfrm_device.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_device.c`
- Purpose: implements XFRM hardware offload plumbing for states, policies, transmit preparation/resume, and netdevice lifecycle validation.
- Important symbols: `validate_xmit_xfrm`, `xfrm_dev_state_add`, `xfrm_dev_policy_add`, `xfrm_dev_offload_ok`, `xfrm_dev_resume`, `xfrm_dev_backlog`, plus notifier-driven `xfrm_api_check`, `xfrm_dev_down`, `xfrm_dev_unregister`.
- Dependencies: depends on `CONFIG_XFRM_OFFLOAD`, `xfrmdev_ops` callbacks on `struct net_device`, GSO helpers, softnet backlog, dst lookup, and state/policy flush helpers.
- Integration role: bridges generic XFRM state/policy logic with device-specific offload implementations, including fallback handling when crypto offload is unsupported or route/device changes invalidate assumptions.
- Risks: transmit path mutates SKB header pointers differently for transport/tunnel/BEET before calling device ops; GSO segmentation, replay/sequence overflow, and backlog resumption are easy failure points; policy offload only supports packet offload mode.
- Study notes: `validate_xmit_xfrm` is the key egress decision point, while `xfrm_dev_state_add` encodes user-facing offload admission rules and fallback semantics.

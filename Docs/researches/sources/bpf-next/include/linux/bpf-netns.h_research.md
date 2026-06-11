# Research: sources/bpf-next/include/linux/bpf-netns.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf-netns.h`
- Purpose: net-namespace-scoped BPF attachment interface.
- Important symbols:
  - `to_netns_bpf_attach_type()` maps only `BPF_FLOW_DISSECTOR` and `BPF_SK_LOOKUP`; everything else becomes `NETNS_BPF_INVALID`.
  - `netns_bpf_mutex` serializes updates.
  - Attach/query/detach/link APIs are declared for `CONFIG_NET`; disabled builds return `-EOPNOTSUPP`.
- Configuration/state:
  - Only compiled featurefully with `CONFIG_NET`.
- Dependencies: mutexes, `net/netns/bpf.h`, UAPI attach types, BPF program types.
- Integration role: narrow control-plane API for namespace-local BPF hooks.
- Risks:
  - Attach-type mapping is intentionally sparse; unsupported types fail by conversion or `-EOPNOTSUPP`.
  - Global mutex implies update serialization but potential contention.
- Study notes: implementation details are elsewhere; this header is mostly attachment surface.

# Research: sources/bpf-next/net/x25/x25_forward.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_forward.c`
- Purpose: optional X.25 call/data forwarding table and forwarding path.
- Important symbols/config: `x25_forward_list`; `x25_forward_call()` creates forwarding entries keyed by LCI/device pair and clones the call request onward; `x25_forward_data()` forwards subsequent data; clear helpers remove state by LCI or device.
- Dependencies/integration: activated by `sysctl_x25_forward`; used from call-receive and generic receive paths.
- Risks/study notes: state is keyed only by `lci` plus device pair, so collision handling is defensive but simple; forwarding allocates persistent entries until clear or device teardown.

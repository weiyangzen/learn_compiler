# Research: sources/bpf-next/fs/ocfs2/cluster/tcp.h

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/tcp.h`
Public transport interface and wire-visible basics for the OCFS2 cluster layer. Key symbols are `struct o2net_msg`, handler typedefs, payload/timeouts constants, `o2net_link_down()`, and exported APIs such as `o2net_send_message[_vec]()`, handler registration, node-map fill, heartbeat callback registration, and transport init/listen control. It bridges generic OCFS2/DLM callers to the TCP implementation and hides most internal state in `tcp_internal.h`. Risk points are the fixed 4 KiB framing budget, mixed kernel/userspace include paths, and `o2net_link_down()`’s errno/state heuristics, which affect higher-layer retry/failure classification.

# Research: sources/bpf-next/fs/ocfs2/cluster/tcp.c

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/tcp.c`
Implements OCFS2’s cluster TCP transport: connection lifecycle, handshake/keepalive, framed message RX/TX, handler dispatch, and heartbeat-driven connect/disconnect policy. Core state lives in `o2net_node` (`o2net_nodes[]`) and refcounted `o2net_sock_container`; important flows are `o2net_set_nn_state()`, `o2net_send_message_vec()`, `o2net_advance_rx()`, `o2net_process_message()`, `o2net_start_connect()`, and accept/listen helpers. It depends on kernel sockets/workqueues/timers plus OCFS2 heartbeat, quorum, nodemanager, and debug/stat configs (`CONFIG_DEBUG_FS`, `CONFIG_OCFS2_FS_STATS`). Main risks are concurrency-heavy shutdown/reconnect races, synchronous TX waits on remote status, strict protocol/timeouts causing forced disconnects, and page-backed RX framing that assumes payloads stay within `O2NET_MAX_PAYLOAD_BYTES`; study `nn_sc_valid` vs `nn_persistent_error`, idle-timeout quorum behavior, and callback registration/unregistration ordering.

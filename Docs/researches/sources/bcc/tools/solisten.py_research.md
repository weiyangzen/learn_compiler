# Research: sources/bcc/tools/solisten.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/solisten.py`
- Purpose: traces `inet_listen()` calls for stream sockets and prints address, port, backlog, PID, and optionally netns.
- Important symbols: `listen_evt_t` packs timestamp, pid, backlog, netns, `proto` field, local port/address, and task; filters are string-substituted as `##FILTER_PID##` and `##FILTER_NETNS##`.
- Dependencies/config: BCC kprobe on `inet_listen`, kernel net namespace support via `CONFIG_NET_NS`, Python address decoding with `inet_ntop`.
- Integration role: a simple listen-event example tool useful for detecting when a service actually starts accepting.
- Risks/study notes: `proto` packs `family << 16 | SOCK_STREAM`, while userland decodes low bits as socket type and high bits as family; it works, but the naming (`proto_family`/`proto_type`) is inverted and easy to misread.

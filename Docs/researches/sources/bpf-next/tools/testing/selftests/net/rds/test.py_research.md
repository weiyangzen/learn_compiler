# Research: sources/bpf-next/tools/testing/selftests/net/rds/test.py

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rds/test.py`
- Purpose and role: core RDS functional test that creates two network namespaces, forces TCP transport instead of loopback transport, exchanges many `AF_RDS` datagrams, exercises RDS getsockopt info paths, and validates end-to-end integrity via rolling hashes.
- Important symbols and dependencies: `netns_socket()` uses `setns()` + `socket.send_fds()` to create sockets inside namespaces; namespace/veth setup via imported `ip()` helper; optional packet loss/corruption/duplication via `tc netem`; send/receive loop with nonblocking sockets + `epoll`; `send_hashes`/`recv_hashes` final integrity check.
- Risks and study notes: very environment-dependent (`AF_RDS`, namespaces, `tcpdump`, `tc`, `sysctl`, Python 3.9+). The hash-based validation tolerates reordered progress but not data corruption/loss beyond what RDS/TCP should recover.

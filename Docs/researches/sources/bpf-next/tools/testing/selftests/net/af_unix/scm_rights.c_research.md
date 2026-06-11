# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/scm_rights.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/scm_rights.c`
Selftest for `SCM_RIGHTS` graph/cycle handling and `SO_PASSRIGHTS` disablement. Variants cover datagram vs stream, listener-backed vs socketpair-backed topologies, optional `MSG_OOB`, and explicit disabled mode via `setsockopt(... SO_PASSRIGHTS, 0)`; tests send FDs in self-referential, cyclic, and SCC-like graphs. Integration role is to catch refcount/inflight-FD accounting bugs and ensure socket counts in `/proc/net/protocols` return to zero in a fresh netns. Study notes: the socket-counting check is a leak detector; disabled-mode assertions expect `EPERM`.

# Research: sources/bpf-next/tools/testing/selftests/net/af_unix/scm_pidfd.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/af_unix/scm_pidfd.c`
Exercises `SCM_PIDFD`, `SO_PASSPIDFD`, `SO_PEERPIDFD`, and credential passing across UNIX stream and datagram sockets, both pathname and abstract. Important helpers parse `/proc/self/fdinfo` (`get_pid_from_fdinfo_file`), decode control messages (`parse_cmsg`), and validate live vs dead-peer pidfds (`cmsg_check`, `cmsg_check_dead` with `PIDFD_GET_INFO`). Integration spans AF_UNIX ancillary delivery, pidfd kernel ABI, process lifecycle, and shared-memory coordination between parent and child. Risks: it depends on newer pidfd ioctls/options, uses fork/exit-status coupling as an oracle, and teardown force-kills the child if anything stalls.

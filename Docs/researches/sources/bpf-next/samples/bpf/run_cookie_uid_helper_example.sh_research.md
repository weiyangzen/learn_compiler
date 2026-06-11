# Research: sources/bpf-next/samples/bpf/run_cookie_uid_helper_example.sh

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/run_cookie_uid_helper_example.sh`
Wrapper script that mounts a temporary bpffs, runs `./per_socket_stats_example` with a pinned-program path and user option, and removes the iptables rule / unmounts on exit. Integration role is to simplify setup/cleanup for the cookie/UID helper sample. Risks are privilege requirements and the assumption that the pinned rule path and command line match the sample’s expectations.

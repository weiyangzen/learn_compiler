# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_attach_cgroup.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_attach_cgroup.c`
Cross-hook cgroup local-storage test: `connect6` populates `socket_cookies`, `sockops` updates the same cgroup storage on connect callback, and `fexit/inet_stream_connect` adds a tracing-side marker. Study focus is that storage is keyed by the socket’s attached cgroup and correlated through `bpf_get_socket_cookie()`.

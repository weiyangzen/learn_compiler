# Research: sources/bpf-next/tools/testing/selftests/net/msg_zerocopy.c

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/msg_zerocopy.c`
Purpose: standalone sender/receiver for exercising `MSG_ZEROCOPY` across `PF_INET/PF_INET6`, `PF_PACKET`, and `PF_RDS`, including stream, datagram, raw, and corked UDP modes. Key state is global `cfg_*` configuration plus counters like `expected_completions`, `completions`, and `next_completion`; main paths are `do_tx()`, `do_rx()`, `do_recv_completion()`, and protocol-specific setup helpers for IP headers and sockaddr state. Dependencies are Linux socket APIs, error queue (`linux/errqueue.h`), RDS cookies/CMSGs, and namespace/test harness scripts that run it in paired endpoints. Risks/study notes: heavy global mutable state, several protocol-specific branches, raw socket assumptions (`IPPROTO_EGP`, `IP_HDRINCL`, hardcoded MAC/header values), and completion handling that treats missing or reordered notifications as diagnostics rather than full failure except for expectation mismatches.

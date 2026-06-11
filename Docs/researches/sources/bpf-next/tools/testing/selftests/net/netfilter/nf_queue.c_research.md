# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nf_queue.c

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nf_queue.c`
Purpose: userspace NFQUEUE consumer/test tool supporting packet counting, delayed verdicts, out-of-order verdicting, bogus verdict injection, GSO flag control, and queue-to-queue redirection. Important symbols are `opts`, `queue_cb()`, netlink config builders (`nfq_build_cfg_*`), `open_queue()`, and `mainloop()`. Dependencies: `libmnl`, nfnetlink queue headers, root/NFQUEUE rules. Risks/study notes: assumes IPv4 in queue bind config, stores only up to 16 out-of-order ids, and intentionally supports malformed behavior for robustness testing.

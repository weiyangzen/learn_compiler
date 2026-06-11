# Research: sources/bpf-next/samples/connector/cn_test.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/connector/cn_test.c`
- Purpose: sample connector kernel module that registers connector callbacks and periodically emits `cn_msg` traffic from a timer.
- Key symbols: `cn_test_id` selects the connector namespace; `cn_test_callback()` logs received messages; `cn_test_timer_func()` allocates a `cn_msg`, fills payload text `"counter = %u"`, and sends via `cn_netlink_send()`.
- Dependencies/integration: depends on Linux connector/netlink infrastructure (`cn_add_callback`, `cn_del_callback`, `cn_netlink_send`, `timer_setup`); intended peer is `ucon.c`.
- Risks/study notes: `nls` is only used by dead `#if 0` code and cleanup, so socket-release paths are mostly vestigial; init increments `cn_test_id.val` to register a second callback and decrements on exit, so teardown order matters; timer continuously reschedules itself every second until `cn_test_fini()`.

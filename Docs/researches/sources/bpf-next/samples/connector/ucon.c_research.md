# Research: sources/bpf-next/samples/connector/ucon.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/connector/ucon.c`
- Purpose: userspace connector client that either subscribes and logs connector traffic or stress-sends empty messages to the sample module.
- Key symbols: `netlink_send()` crafts a raw `NLMSG_DONE` packet containing `struct cn_msg`; `CN_TEST_IDX`/`CN_TEST_VAL` must match the kernel module ID; `-s` enables send mode.
- Dependencies/integration: uses PF_NETLINK/`NETLINK_CONNECTOR`, `bind()`, `poll()`, `recv()`, and Linux connector headers; interoperates directly with `cn_test.c`.
- Risks/study notes: binds with `nl_groups = -1`, which subscribes broadly; send path blasts `10 * 1000` messages with minimal validation; output records only header metadata, not payload contents.

# Research: sources/bpf-next/samples/connector/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/connector/Makefile`
- Purpose: kbuild fragment for connector samples.
- Key config: builds kernel module `cn_test.o` under `CONFIG_SAMPLE_CONNECTOR`; builds userspace program `ucon` when the toolchain can link (`CONFIG_CC_CAN_LINK`); adds `usr/include` to userspace compile flags.
- Integration: pairs the kernel-side connector sample with a matching netlink client.

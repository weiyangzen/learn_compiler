# Research: sources/bpf-next/net/hsr/Makefile

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/Makefile`
- Purpose: build manifest for HSR/PRP runtime and optional KUnit tests.
- Important symbols/configuration: `obj-$(CONFIG_HSR) += hsr.o`, `hsr-y := ...`, `hsr-$(CONFIG_DEBUG_FS) += hsr_debugfs.o`, `obj-$(CONFIG_PRP_DUP_DISCARD_KUNIT_TEST) += prp_dup_discard_test.o`.
- Dependencies/integration: debugfs support is compiled conditionally; the core object links device, frame, netlink, slave, and forwarding logic.
- Risks/study notes: object layout reflects the subsystem split between topology/device management and duplicate-discard/forwarding logic.

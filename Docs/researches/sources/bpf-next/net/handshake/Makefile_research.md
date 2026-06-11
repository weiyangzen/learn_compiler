# Research: sources/bpf-next/net/handshake/Makefile

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/Makefile`
- Purpose: build manifest for the generic handshake subsystem and its optional KUnit test object.
- Important symbols/configuration: `obj-y += handshake.o`, `handshake-y := alert.o genl.o netlink.o request.o tlshd.o trace.o`, `obj-$(CONFIG_NET_HANDSHAKE_KUNIT_TEST) += handshake-test.o`.
- Dependencies/integration: declares a composite object `handshake.o` from core sources; test build is feature-gated by Kconfig.
- Risks/study notes: the split cleanly separates runtime code from unit tests; any symbol exported only for tests is expected to be conditioned elsewhere.

# Research: sources/bpf-next/tools/testing/selftests/net/openvswitch/Makefile

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/openvswitch/Makefile`
- Purpose: kselftest make fragment for the Open vSwitch selftest directory.
- Important symbols/configuration: `top_srcdir`; `CFLAGS += -Wall -Wl,--no-as-needed -O2 -g -I$(top_srcdir)/usr/include $(KHDR_INCLUDES)`; `TEST_PROGS := openvswitch.sh`; `TEST_FILES := ovs-dpctl.py`; `EXTRA_CLEAN := test_netlink_checks`; includes `../../lib.mk`.
- Dependencies: kselftest build system via `lib.mk`; kernel headers via `KHDR_INCLUDES`; any referenced scripts/binaries.
- Integration role: declares which artifacts are executable tests vs ancillary files and inherits the common selftest build/install rules.
- Risks/study notes: no custom build targets here, so behavior is almost entirely delegated to `lib.mk`; `-Wl,--no-as-needed` is notable because it affects link semantics if compiled helpers are added later.

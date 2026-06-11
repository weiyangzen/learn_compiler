# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/Makefile

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/Makefile`
Purpose: build-and-test manifest for OpenVPN DCO selftests. It assembles `ovpn-cli`, declares runtime assets (`common.sh`, peer tables, JSON goldens, YNL CLI), lists scenario scripts in `TEST_PROGS`, and wires in `../../lib.mk`; dependency resolution is via `pkg-config` with explicit fallbacks for mbedTLS and libnl include/lib paths. Risks/study notes: the Makefile assumes matching libnl/mbedTLS package names (`*-3`) or legacy fallback names, so distro naming mismatches can break local builds.

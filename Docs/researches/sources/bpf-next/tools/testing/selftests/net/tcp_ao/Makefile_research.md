# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/Makefile

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/Makefile`
- Purpose: build glue for TCP-AO selftests, generating IPv4 and IPv6 variants and a shared static support library.
- Important symbols/config: `TEST_BOTH_AF` enumerates common test sources; `_ipv4` and `_ipv6` binaries are synthesized into `TEST_GEN_PROGS`. Static library is `$(OUTPUT)/lib/libaotst.a`.
- Core implementation: compiles `lib/*.c` into archive objects, links each test twice, and injects per-target flags such as `-DIPV6_TEST`, `-DTEST_ICMPS_ACCEPT`, and `-lm` for `bench-lookups`.
- Dependencies/integration: includes `../../lib.mk`, depends on kernel headers via `$(KHDR_INCLUDES)` and `../../../../include/`. `HOSTAR` is used for the archive step.
- Risks/study notes: all feature selection is compile-time, so reading a single `.c` file requires tracking whether `_ipv4`, `_ipv6`, or target-specific `CFLAGS` materially change behavior.

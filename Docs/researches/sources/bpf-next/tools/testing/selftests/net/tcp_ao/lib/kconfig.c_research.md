# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/kconfig.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/kconfig.c`
- Purpose: runtime feature detector for kernel capabilities required or optionally consumed by TCP-AO selftests.
- Important symbols/config: `enum test_needs_kconfig`, static `kconfig[]` table of probe functions, and human-readable `tests_skip_reason[]`.
- Core implementation: lazily probes support for netns, veth, TCP-AO, TCP-MD5, VRF, and ftrace, caching the resulting errno-style status under a mutex. Probes are behavioral, e.g. attempting `setsockopt(TCP_AO_ADD_KEY)` or creating a VRF/veth.
- Dependencies/integration: called through `kernel_config_has()` from both tests and helper layers. `has_ftrace()` delegates to `test_setup_tracing()`, so feature detection can have side effects.
- Risks/study notes: this is not true Kconfig parsing; it infers support from live-kernel behavior, which is better for selftests but can conflate “disabled”, “unsupported”, and “permission/environment” failures.

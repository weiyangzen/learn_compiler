# Research: sources/bpf-next/tools/testing/selftests/bpf/unpriv_helpers.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/unpriv_helpers.c`
- Purpose: helper for deciding whether unprivileged BPF selftests should run.
- Important symbols/config: `open_config()` tries `/boot/config-$(uname -r)` then `/proc/config.gz`; `config_contains()` scans gzipped kernel config; `cmdline_contains()` scans `/proc/cmdline`; `get_mitigations_off()` checks `mitigations=off` or `CONFIG_CPU_MITIGATIONS=y`; `get_unpriv_disabled()` combines sysctl state with mitigation checks.
- Dependencies/integration: uses zlib `gz*` APIs, `uname`, `/proc/sys/kernel/unprivileged_bpf_disabled`, kernel config files, and boot cmdline. Test harnesses can gate unprivileged runs by calling a single boolean helper.
- Risks: `cmdline_contains()` compares with `strncmp(c, pat, strlen(c))`, which is prefix-oriented in the wrong direction and may match unexpectedly when token lengths differ. The code intentionally fails closed: unknown mitigation status disables unpriv tests.
- Study notes: useful for understanding environmental assumptions behind BPF unprivileged verifier coverage.

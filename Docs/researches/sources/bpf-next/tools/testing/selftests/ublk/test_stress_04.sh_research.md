# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_04.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_04.sh`
Purpose: zero-copy stress test for killing ublk daemons during I/O. Key flags: mixes `-z`, `--auto_zc`, `--auto_zc_fallback`, `--no_ublk_fixed_fd`, and optionally per-I/O-task threading. Integration role: crash-path equivalent of `_03`, expanding coverage to fixed-fd and auto-registration behavior. Risks/study notes: some targets use `--no_ublk_fixed_fd` and some do not, so comparisons across branches are not perfectly uniform.

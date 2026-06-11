# Research: sources/bpf-next/tools/perf/tests/shell/amd-ibs-swfilt.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/amd-ibs-swfilt.sh`
- Purpose: verifies AMD IBS `swfilt` format handling and filtering behavior.
- Important symbols/config: checks existence of `ibs_op` PMU and `format/swfilt`; asserts plain modifiers like `/u` fail without `swfilt`; verifies `swfilt/u`, `swfilt=1/k`, `ibs_fetch/swfilt/u`, and system-wide modes; inspects `perf script -F misc` output to ensure filtered samples do not leak unwanted user/kernel samples.
- Dependencies/integration: depends on IBS PMUs in sysfs, `perf_event_paranoid`, and `perf record|script`.
- Risks/study notes: hardware- and privilege-sensitive; many branches deliberately exit `2` for skip rather than failure.

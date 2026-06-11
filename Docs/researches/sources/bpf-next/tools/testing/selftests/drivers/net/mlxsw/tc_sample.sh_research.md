# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_sample.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_sample.sh`
- Purpose: comprehensive tc-sample validation suite covering global matchall sampling, ACL-based sampling, rate bounds, conflict rules, and metadata fields such as ingress/egress ifindex, out-tc, congestion occupancy, and latency.
- Key symbols/config: `psample_capture_start`/`stop` run external `psample` into `CAPTURE_FILE`; tests include `tc_sample_rate_test`, `tc_sample_conflict_test`, `tc_sample_md_*`, `tc_sample_acl_*`; LAG variants use `bond` devices on both host and router sides.
- Dependencies / study notes / risks: sources `lib.sh`, `devlink_lib.sh`, `mlxsw_lib.sh`, and requires `psample` from libpsample. Several metadata tests are Spectrum-2+ only; rate assertions allow ±25%, and occupancy/latency checks depend on sampled text output format and prolonged traffic generation.

# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower.sh`
- Purpose: extensive Spectrum-2 ACL/TCAM behavioral suite covering A-TCAM, C-TCAM spill, eRP/delta handling, Bloom filter correctness, rehash/migration tracepoints, and upper bounds like max eRP entries or ACL group size.
- Key symbols/config: `tcflags` starts as `skip_hw` then reruns with `skip_sw` if offload is available; major tests include `single_mask_test`, `identical_filters_test`, `multiple_masks_test`, `ctcam_edge_cases_test`, `delta_*`, `bloom_*`, `max_erp_entries_test`, `collision_test`; tracepoint helpers use `perf record` and `perf script`.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, `devlink_lib.sh`; depends on `perf`, devlink runtime param `acl_region_rehash_interval`, and many `tc filter` insert/delete sequences. This is one of the most stateful files in the set, and several tests explicitly only make sense in `skip_sw` offload mode.

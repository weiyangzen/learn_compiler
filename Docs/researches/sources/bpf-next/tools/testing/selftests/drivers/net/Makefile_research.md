# Research: sources/bpf-next/tools/testing/selftests/drivers/net/Makefile

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/Makefile`
Top-level net driver selftests manifest: includes shared Python/shell helper trees, lists generated helpers like `napi_id_helper`, enumerates Python tests, and wires YNL code generation for `psp` via `../../net/ynl.mk`. Integration role is mostly build/discovery orchestration for the driver-focused networking suite.

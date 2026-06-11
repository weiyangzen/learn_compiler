# Research: sources/bpf-next/tools/testing/selftests/drivers/gpu/drm_mm.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/gpu/drm_mm.sh`
Tiny module-based smoke test for `test-drm_mm`: skip if the module is unavailable, otherwise load then unload it and print success. Integration role is to trigger in-kernel DRM MM API selftests with kselftest-style exit codes.

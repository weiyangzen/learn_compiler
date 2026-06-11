# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_drv.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_drv.py`
Purpose: driver-focused RSS resizing checks, especially around indirection-table sizing, fold/unfold behavior, user-size floors, and failed-resize non-corruption. Important symbols are `_test_rss_indir_size()`, `_maybe_create_context()`, `_require_dynamic_indir_size()`, and the variantized tests that run against main and extra contexts. Dependencies are `NetDrvEnv`, `EthtoolFamily`, netlink RSS create/delete/set, and ioctl `ethtool -L/-X`; integration role is narrow validation of driver resize policy rather than traffic behavior. Risks/study notes: assumes dynamic table resizing is optional and skips static-table devices, uses explicit periodic/non-periodic patterns to distinguish real folding from silent reset, and depends on current `CmdExitFailure` behavior for rejected resizes.

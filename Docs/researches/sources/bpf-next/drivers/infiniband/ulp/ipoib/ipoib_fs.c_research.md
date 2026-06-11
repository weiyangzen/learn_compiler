# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_fs.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_fs.c`
- Purpose: debugfs support for inspecting multicast group cache and SA path cache when `CONFIG_INFINIBAND_IPOIB_DEBUG` is enabled.
- Important symbols/configuration: creates a root debugfs dir `ipoib`; per-netdev files are `<ifname>_mcg` and `<ifname>_path`. `format_gid()` renders GIDs, and seq iterators delegate to `ipoib_mcast_iter_*` / `ipoib_path_iter_*`.
- Integration role: `ipoib_register_debugfs()`/`ipoib_unregister_debugfs()` are called at module init/exit, while per-device file creation/removal is triggered by notifier flows in `ipoib_main.c`.
- Dependencies: Linux debugfs and seq_file APIs; relies entirely on iterator helpers implemented elsewhere rather than walking driver internals directly.
- Risks/study notes: this file is read-only plumbing, but correctness depends on iterator snapshot semantics in other files. Output is diagnostic, not stable ABI.

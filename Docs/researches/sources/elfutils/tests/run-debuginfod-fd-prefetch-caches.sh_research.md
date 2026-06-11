# Research: sources/elfutils/tests/run-debuginfod-fd-prefetch-caches.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-fd-prefetch-caches.sh`
Purpose: tests debuginfod fd-cache and prefetch-cache limits, primarily the cap on prefetched file descriptors and the reuse path. Important configuration: `--fdcache-fds=1`, `--fdcache-prefetch-fds=1`, `--fdcache-prefetch=2`, metrics checks for `fdcache_prefetch_count` and `fdcache_op_count{op="prefetch_access"}`; a second mb-limit block is explicitly disabled as unreliable. Integration role is cache-eviction/resource-bound behavior inside debuginfod. Risks: metric-driven, tuned to small caps, and the disabled block documents known test instability.

# Research: sources/bpf-next/lib/zstd/compress/zstd_preSplit.c

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_preSplit.c`
Purpose: implements a heuristic pre-splitter for fixed 128 KB blocks, attempting to choose a better internal split point when the block’s byte-pattern distribution changes.

Important symbols/configuration:
- Threshold constants: `BLOCKSIZE_MIN`, `THRESHOLD_PENALTY_RATE`, `THRESHOLD_BASE`, `THRESHOLD_PENALTY`.
- Fingerprinting parameters: `HASHLENGTH`, `HASHLOG_MAX`, `HASHTABLESIZE`, `KNUTH`.
- Core data structures: `Fingerprint` and `FPStats`.
- Two strategies:
  - `ZSTD_splitBlock_fromBorders()`: cheap compare of start/end fingerprints, then choose `32 KB`, `64 KB`, or `96 KB`.
  - `ZSTD_splitBlock_byChunks()`: chunk-by-chunk scan over `8 KB` segments with multiple sampling levels.
- Public entry point: `ZSTD_splitBlock()` with `level` 0..4.

Dependencies/integration:
- Uses `HIST_add()` for raw byte histograms and generic fingerprint hashing helpers built locally.
- Requires caller-supplied aligned workspace sized by `ZSTD_SLIPBLOCK_WORKSPACESIZE`.

Risks:
- Strict assumptions: only full `128 KB` blocks are accepted; many assertions depend on that.
- `BLOCKSIZE_MIN` is defined but not used in visible code, suggesting either stale tuning or use elsewhere.
- `flushEvents()` and `removeEvents()` are dead in this snippet except for `(void)` suppression, so incremental designs were likely abandoned.

Study notes:
- This is a heuristic splitter, not entropy coding or match finding.
- The algorithm compares normalized sampled 2-byte fingerprints rather than exact content.
- Level 0 is a very cheap border/middle heuristic; levels 1..4 trade more work for better split detection.

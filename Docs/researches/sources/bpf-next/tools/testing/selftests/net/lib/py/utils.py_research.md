# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/utils.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/utils.py`
Core Python execution/utilities layer: wraps foreground/background subprocesses (`cmd`, `bkg`), ksft ready/wait pipe coordination, deferred cleanup (`defer`), common tool entrypoints (`ip`, `bpftool`, `ethtool`, `bpftrace`), random port allocation, and polling helpers for ports/files. It depends on `subprocess`, `select`, `socket`, JSON parsing, and local command availability; integration role is the substrate used by nearly every Python selftest helper. Risks: string commands are naïvely split on spaces when `shell=None`, background termination semantics vary, and global defer state must be armed by the harness. Study note: `cmd(..., ksft_ready/ksft_wait=...)` is the bridge that lets native helpers synchronize startup/shutdown with Python tests.

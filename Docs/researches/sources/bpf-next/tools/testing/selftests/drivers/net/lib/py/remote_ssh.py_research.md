# Research: sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/remote_ssh.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/remote_ssh.py`
Purpose: SSH-backed remote backend for endpoint tests against another host. Important symbols are `cmd()` using `ssh -q`, `_mktmp()`/`deploy()` which lazily create a random remote tmpdir and copy binaries via `scp`, and `__del__()` cleanup of that tmpdir. Dependencies are `ssh`, `scp`, random names, and the generic `cmd()` helper for remote cleanup. Risks/study notes: cleanup is best-effort in `__del__`, remote tmpdir lifetime is object-scoped, and deploy filenames are randomized but not content-addressed.

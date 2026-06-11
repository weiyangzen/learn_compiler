# Research: sources/bpf-next/tools/testing/selftests/kselftest/prefix.pl

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kselftest/prefix.pl`
- Purpose: streaming prefix filter that prepends `"# "` to every output line without line buffering delays.
- Important symbols: `STDOUT->autoflush(1)`, bytewise `sysread`, `needed` flag.
- Dependencies/config: Perl with `IO::Handle`.
- Integration role: used by `runner.sh` to prefix nested test output so it remains KTAP-comment-safe.
- Risks: byte-by-byte processing is simple and robust but inefficient for large output volumes.
- Study notes: this exists specifically because `sed` fallback is line-buffered and can lose interactivity.

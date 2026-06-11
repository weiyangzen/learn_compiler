# Research: sources/bpf-next/tools/testing/selftests/splice/default_file_splice_read.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/splice/default_file_splice_read.c`
Purpose: minimal reproducer that splices from stdin to stdout with an oversized byte count. Important symbols: single `splice(0, 0, 1, 0, 1<<30, 0)` call. Dependencies/integration: validated by `default_file_splice_read.sh` to ensure EOF on `/dev/null` does not leak data. Risks/study notes: no error checking by design; behavior is judged entirely by wrapper output length.

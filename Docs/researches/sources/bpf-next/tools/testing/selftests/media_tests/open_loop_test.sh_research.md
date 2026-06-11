# Research: sources/bpf-next/tools/testing/selftests/media_tests/open_loop_test.sh

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/media_tests/open_loop_test.sh`
Purpose: infinite wrapper around `media_device_open` for repeated single-shot open/info checks.

Important symbols/configuration: targets `/dev/media$1`, prints loop count and captured command output.

Dependencies: local `./media_device_open`, bash.

Integration role: convenience script for manual stress testing while rebinding devices.

Risks: no termination or validation; path argument is positional and unchecked.

Study notes: pairs naturally with `bind_unbind_sample.sh`.

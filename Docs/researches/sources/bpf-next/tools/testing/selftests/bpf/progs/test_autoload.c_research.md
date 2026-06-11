# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_autoload.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_autoload.c`
Autoload test with two safe raw tracepoint programs and one intentionally problematic fentry program on a nonexistent target. The point is to verify that disabling autoload for `prog3` avoids load failure while `prog1/prog2` still work.

# Research: sources/bpf-next/tools/perf/tests/shell/base_probe/test_adding_blacklisted.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_adding_blacklisted.sh`
- Purpose: ensures blacklisted kprobe targets cannot be added and do not appear in listings.
- Important symbols/config: reads `/sys/kernel/debug/kprobes/blacklist`, tries each blacklisted symbol with `perf probe`, and validates stderr against skip/not-found/error regexes; handles a known broken-DWARF path (`decl_line` missing) specially.
- Dependencies/integration: uses shared probe-test environment from `common/init.sh` plus Perl regex checkers.
- Risks/study notes: strongly dependent on kernel blacklist contents and DWARF quality in `vmlinux`.

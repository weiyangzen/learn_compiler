# Research: sources/bpf-next/tools/perf/tests/shell/script_perl.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/script_perl.sh`
Validates generated Perl scripts from `perf script -g`. It sets `PERF_EXEC_PATH` to prefer in-tree scripts, checks `libperl` support, records either `sched:sched_switch` or fallback `task-clock`, generates a Perl script, runs it, and checks for expected callback output (`sched::sched_switch` or Perl `Data::Dumper`’s `$VAR1`). Dependencies are libperl-enabled perf, Perl runtime, and a recordable event. Integration role is language-binding coverage for trace-script generation and execution. Risk: success criteria depend on generated script conventions.

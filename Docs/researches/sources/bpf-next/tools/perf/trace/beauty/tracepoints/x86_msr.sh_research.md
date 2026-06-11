# Research: sources/bpf-next/tools/perf/trace/beauty/tracepoints/x86_msr.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/tracepoints/x86_msr.sh`
Generates three MSR tables from `msr-index.h`: low common MSRs, `0xc0000...` x86-64-specific MSRs, and `0xc0010...` AMD/KVM MSRs, along with offset macros for the latter ranges. It explicitly excludes some colliding or overly broad names (for example `K6_WHCR`), so symbol coverage is pragmatic rather than complete.

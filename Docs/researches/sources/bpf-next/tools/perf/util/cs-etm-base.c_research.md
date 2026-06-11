# Research: sources/bpf-next/tools/perf/util/cs-etm-base.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cs-etm-base.c`
- Purpose: non-OpenCSD parts of CoreSight ETM auxtrace processing, mainly auxtrace-info validation and metadata printing.
- Important symbols/config: format-string tables for global and per-CPU metadata; `cs_etm__process_auxtrace_info`; version-specific printers `cs_etm__print_cpu_metadata_v0/v1`; support for ETMv3, ETMv4, and ETE magic values.
- Dependencies: `cs-etm.h`, perf auxtrace event ABI, `dump_trace`, and the out-of-scope `cs_etm__process_auxtrace_info_full`.
- Integration role: performs cheap header sanity checks and optional human-readable dumps before delegating to the full decoder that requires OpenCSD.
- Risks: format tables are indexed by enum values and depend on exact header layout; unknown header versions or magic values abort processing; printing goes to `stdout`, so this is diagnostic rather than library-pure.
- Study notes: version 1 and 2 share the same print path; version 2 differs only in bit flags per the comment.

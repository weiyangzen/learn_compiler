# Research: sources/bpf-next/tools/perf/util/trace_augment.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace_augment.h`
Feature-gated declarations for augmented syscall tracing via BPF skeletons. Important exported operations prepare BPF, create/read output maps, filter PIDs, resolve programs by title, and clean up. Integration role is optional syscall enrichment plumbing; without `HAVE_BPF_SKEL`, all calls become benign stubs or failure returns. Study note: the header makes the fallback contract explicit, so callers must handle “feature absent” cleanly.

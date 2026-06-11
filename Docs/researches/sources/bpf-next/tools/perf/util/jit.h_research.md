# Research: sources/bpf-next/tools/perf/util/jit.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/jit.h`
Minimal API for JIT dump processing and record injection. `jit_process()` converts a JIT marker mmap/dump into perf output records, while `jit_inject_record()` is declared for a higher-level injection path not shown here. Integration role is narrow but ABI-relevant: these functions bridge JIT-produced metadata into perf’s file/event stream. Risk is low in the header itself.

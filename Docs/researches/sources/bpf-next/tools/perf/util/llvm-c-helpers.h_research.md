# Research: sources/bpf-next/tools/perf/util/llvm-c-helpers.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/llvm-c-helpers.h`
C-visible declarations for the LLVM bridge. It defines the flattened inline-frame struct and documents ownership/return conventions for `llvm_addr2line()` and the simpler code/data name helpers. Integration role is purely ABI bridging between C callers and the C++ implementation. Risk is low; the main contract to remember is that callers own all returned strings and any `inline_frames` array.

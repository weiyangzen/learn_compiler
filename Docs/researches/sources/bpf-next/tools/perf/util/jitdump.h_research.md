# Research: sources/bpf-next/tools/perf/util/jitdump.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/jitdump.h`
Defines the on-disk JIT dump file format: global header magic/version/flags, per-record prefix, record type enum, load/move/debug/unwinding record layouts, and helpers for iterating variable-length debug entries. This file is ABI-critical because `jitdump.c` parses it directly and external JIT runtimes are expected to emit it. Important configuration bits are endianness magic (`JITHEADER_MAGIC[_SW]`) and `JITDUMP_FLAGS_ARCH_TIMESTAMP`. Risk is compatibility-sensitive; any format evolution must preserve parser expectations around sizes, padding, and flexible-array payloads.

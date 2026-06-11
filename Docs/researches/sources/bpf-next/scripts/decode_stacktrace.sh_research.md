# Research: sources/bpf-next/scripts/decode_stacktrace.sh

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/decode_stacktrace.sh`
- Purpose: post-processes kernel stack traces into symbol/file/line information, including module and debuginfod support.
- Important symbols/config: tool prefix/suffix logic honors `LLVM` and `CROSS_COMPILE`; `find_module()`, `parse_symbol()`, and `handle_line()` are the core decoders; `-R` toggles caller-vs-return-address interpretation.
- Dependencies/integration: shells out to `readelf`, `addr2line`, `nm`, `gdb`, optional `debuginfod-find`, and optional Rust demangler (`llvm-cxxfilt`/`c++filt`); consumes raw kernel logs on stdin.
- Risks: parsing is format-sensitive to stack trace text conventions; associative-array caching falls back when shell lacks support; symbol math intentionally subtracts 1 for caller decoding, which is heuristic.
- Study notes: auto base-path detection uses `kernel_init+0x0/0x0`; module lookup prefers debug-info-bearing `.ko` files and warns when only stripped modules are found.

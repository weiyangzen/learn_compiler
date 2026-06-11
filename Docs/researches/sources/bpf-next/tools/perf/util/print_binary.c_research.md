# Research: sources/bpf-next/tools/perf/util/print_binary.c

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/print_binary.c`
Generic binary pretty-printer helper. `binary__fprintf()` walks a byte buffer in power-of-two line widths, emits structured printer callbacks for address/hex/ascii regions, and `is_printable_array()` tests whether a NUL-terminated buffer is printable text. Dependencies are minimal: only the callback contract from `print_binary.h` and kernel helpers like `roundup_pow_of_two`. Integration role: reusable formatting utility for places that want pluggable hex-dump rendering instead of hardcoded output. Visible study point: `BINARY_PRINT_SEP` is invoked without adding its return value to `printed`, so total byte-count reporting may be intentionally partial or accidentally inconsistent.

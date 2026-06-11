# Research: sources/bpf-next/tools/perf/builtin-inject.c

Source group: `group-004441-a214a0daa8d2`
Grouped report: `Docs/researches/groups/group-004441-a214a0daa8d2_research.md`

## `sources/bpf-next/tools/perf/builtin-inject.c`
- Purpose: implements `perf inject`, a high-complexity event-stream transformer that can repipe perf data while injecting build IDs, synthesizing itrace output, merging jitdump data, converting callchains, rewriting mmap events, and merging guest perf streams.
- Important symbols/config:
  - `struct perf_inject` is the command state hub: output mode, build-id rewrite style, auxtrace/itrace options, guest session state, temporary buffers, and repipe accounting.
  - `enum build_id_rewrite_style` selects header build-id injection vs mmap2-with-build-id rewriting, in lazy or all-DSO modes.
  - `struct guest_session` encapsulates secondary guest-file processing, ID/TID mapping tables, TSC conversion, temporary event spool file, and staged event injection.
- Dependencies/integration:
  - Deeply tied to perf session internals: `perf_tool` callbacks, feature/header copying, auxtrace index handling, DSO/map/thread/nsinfo management, synthetic event generation, ordered events, and sample ID machinery.
  - Optional feature hooks depend on JIT dump, DWARF callchains, zstd decompression, trace events, and virtual-machine time correlation support.
- Main flows:
  - Default mode repipes every event through `perf_event__repipe_*` handlers.
  - Build-ID modes intercept mmap/mmap2 or samples to synthesize build-id-bearing events and/or rewrite headers.
  - `--itrace` swaps in AUX handlers and can strip original events.
  - `--guest-data` starts a second session, maps guest IDs/VCPUs into host space, converts guest timestamps, and injects guest events in timestamp order via `finished_init`/`finished_round`.
  - `--convert-callchain` reconstructs user callchains from DWARF stack+regs and rewrites sample payloads without raw stack/register data.
- Risks:
  - This file is stateful and branchy; many behaviors depend on mutually exclusive options and callback rewiring in `__cmd_inject()`.
  - Guest injection path is especially delicate: host/guest ordering, ID header resizing, VCPU-to-host CPU mapping, and TSC conversion all must line up.
  - Feature/header rewriting is easy to get subtly wrong; `keep_feat()` intentionally drops or rewrites many sections.
  - External command use for kcore copying (`system("cp -r ...")`) is shell-dependent and not robust against unusual paths.
- Study notes:
  - Read from `cmd_inject()` first to see option gating, then `__cmd_inject()` to understand which callback graph is installed for each mode.
  - There are really several sub-tools here; study one feature path at a time rather than trying to hold the whole file at once.

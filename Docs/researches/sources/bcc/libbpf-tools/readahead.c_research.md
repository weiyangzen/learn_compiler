# Research: sources/bcc/libbpf-tools/readahead.c

Source group: `group-000068-854d89c810dd`
Grouped report: `Docs/researches/groups/group-000068-854d89c810dd_research.md`

## `sources/bcc/libbpf-tools/readahead.c`

Purpose: CLI/front-end for the `readahead` tool. It selects compatible kernel attach points across versions, loads/attaches the BPF object, waits for the requested duration, then prints unused/total page counts and a log2 histogram of access latency.

Important symbols/configuration:
- `env`: only `duration` and `verbose`.
- `readahead__set_attach_target()`: retargets the `do_page_cache_ra` probes across kernel symbol renames (`page_cache_ra_order`, `do_page_cache_ra`, `__do_page_cache_readahead`).
- `attach_access()`: enables either `folio_mark_accessed` or `mark_page_accessed`.
- `attach_alloc_ret()`: enables one of `filemap_alloc_folio_noprof`, `filemap_alloc_folio`, or `__page_cache_alloc`.
- `sig_handler()` sets `exiting`, though current control flow still relies on `sleep(env.duration)`.

Dependencies:
- Generated skeleton `readahead.skel.h`.
- Shared histogram ABI from [`readahead.h`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/readahead.h).
- `trace_helpers.h` for `fentry_can_attach` and `print_log2_hist`.
- libbpf object/program attach APIs.

Integration role:
- Performs version-adaptive autoload/attach selection so the same BPF object can work across multiple kernel layouts.
- Reads summary results directly from `obj->bss->hist`, which requires kernel support for mmap-able BPF global data.

Risks:
- `sleep(env.duration)` is called even when default `duration == -1`; behavior of negative `sleep` arguments is undesirable because `sleep` takes an unsigned value after conversion.
- `exiting` is set by SIGINT but never polled; Ctrl-C interrupts `sleep`, but the flag itself is unused.
- The tool hard-fails if BSS mmap support is unavailable instead of falling back to a map-based path.
- Attach-target logic is explicit and version-sensitive; future kernel renames will require updates.

Study notes:
- This file’s main complexity is compatibility handling, not data processing.
- The output text says “Hit Ctrl-C to end,” but the duration default makes that path especially important.

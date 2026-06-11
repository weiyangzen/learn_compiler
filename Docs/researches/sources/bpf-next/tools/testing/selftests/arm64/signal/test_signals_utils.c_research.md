# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals_utils.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals_utils.c`
- Purpose/role: shared runtime for signal tests: installs handlers, checks feature availability, routes expected signals, copies `ucontext_t`, and finalizes results.
- Key symbols/deps/risks: `default_handler()` dispatches to `handle_signal_unsupported/trigger/ok/copyctx`; `default_setup()`, `test_init()`, `test_run()`, `test_result()` implement the framework; `sig_copyctx` is reserved as an internal SIGTRAP service signal. Risk: global process-wide handlers and feature state make tests intentionally single-purpose per process.

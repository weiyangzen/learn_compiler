# Research: sources/binutils-gdb/gold/testsuite/plugin_test_wrap_symbols_1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_wrap_symbols_1.cc`
Purpose: main/wrapper side for wrap-symbol testing. It defines `__wrap_hello` and `__wrap_jello` delegating to `__real_*`, declares `hello/jello`, and provides trivial `main`; integration is to trigger linker `--wrap` symbol bookkeeping exposed to the plugin. Study note: `extern "C"` stabilizes symbol names.

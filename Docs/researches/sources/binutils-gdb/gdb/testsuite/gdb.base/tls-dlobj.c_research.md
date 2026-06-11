# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/tls-dlobj.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-dlobj.c`
Purpose: complex TLS test with dynamic loading/unloading of multiple DSOs. It defines main-program TLS vars, `set_tls_main_var`, `load_dso()` that `dlopen`s a DSO and resolves setter/TLS symbols, then `main` repeatedly loads/unloads `OBJ1..OBJ4`, updates TLS values through function pointers `s0..s11`, and hits many `use_it(0)` breakpoints. Risk/study note: this is explicitly about TLS object lifetime across `dlclose`/`dlopen`; ordering and value patterns encode expected visibility.

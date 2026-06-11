# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ld-le-small.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ld-le-small.s`
Small-model TLS Local Dynamic to Local Exec relaxation candidate. `main` performs `:tlsldm:` via `adrp/add`, calls `__tls_get_addr`, then adds `#:dtprel_hi12:` and `#:dtprel_lo12_nc:` for `global_a0`. Integration role is LD-to-LE relaxation testing under page-based model. Study note: compiler-like structure makes final rewritten code easy to inspect.

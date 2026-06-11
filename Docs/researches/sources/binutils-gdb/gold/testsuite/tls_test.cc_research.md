# Research: sources/binutils-gdb/gold/testsuite/tls_test.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/tls_test.cc`
- Purpose: core TLS runtime test library covering uninitialized/initialized TLS, static/global TLS, address-taking, cross-file TLS, OpenMP TLS-common hook, and 128-bit TLS object behavior.
- Symbols/config: many `__thread` vars (`v1..v6`, `p1/p2`, `v12`, extern `o1/o2/o3`), helpers `f5a/b`, `f6a/b`, `f10a/b`, tests `t1..t12`, `t_last`, macro `CHECK_EQ_OR_RETURN`. Integration: linked with `tls_test_main.cc` and `tls_test_file2.cc`, optionally as shared library. Risk/study: thread-local state progression is order-sensitive; comments describe the intended thread choreography.

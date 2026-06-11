# Research: sources/binutils-gdb/gold/testsuite/tls_pie_test.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/tls_pie_test.sh`
- Purpose: ensures PIE executables with TLS symbols do not retain dynamic relocations for known-at-link-time TLS offsets.
- Deps/role: rejects `o1 + 0`, `o2 + 0`, `o3 + 0` in relocation dump. Risk/study: negative test; exact dump syntax matters.

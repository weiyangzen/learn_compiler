# Research: sources/bpftrace/tests/mocks.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/mocks.cpp`
- Purpose: provides concrete mock implementations and canned data for kernel/user symbol, BTF, probe, and runtime tests.
- Important symbols: `MockKernelInfo` methods returning fixed modules/functions/tracepoints/BTF; `MockUserInfo` symbol and USDT probe sets; `get_mock_function_info()`, `get_real_user_info()`, `setup_mock_bpftrace()`, `get_mock_bpftrace()`, `get_strict_mock_bpftrace()`.
- Dependencies: `data_source_btf.h`, symbol-layer headers, `gmock` mock styles, and the `btf_data` blob for `vmlinux`.
- Integration role: centralizes deterministic fixtures so parser/semantic tests do not depend on the host kernel or binaries.
- Risks/study notes: many helpers use static shared state, so accidental mutation would leak across tests; `load_btf()` only returns real data for `"vmlinux"`; symbol inventories are intentionally tiny and may hide edge cases.

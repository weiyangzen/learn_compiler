# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_bin_info.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_bin_info.py`
- Purpose/key symbols: Python parametrization wrapper for `bin-info-test.bin` across multiple architectures. `_ARCH_PARAMS` supplies arch-specific addresses/offsets/CRC values; `_run_bin_info_test()` injects them via env vars.
- Dependencies/integration: Uses `bt_tests_utils` to locate built Catch2 binaries and execute named test cases against per-arch test asset directories.
- Risks/study notes: Hard-coded arch data is part of the ABI contract for the compiled samples. If binaries change, this mapping must be updated in lockstep.

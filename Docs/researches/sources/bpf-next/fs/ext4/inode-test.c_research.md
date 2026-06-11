# Research: sources/bpf-next/fs/ext4/inode-test.c

Source group: `group-003571-8c72ccf30f4c`
Grouped report: `Docs/researches/groups/group-003571-8c72ccf30f4c_research.md`

## `sources/bpf-next/fs/ext4/inode-test.c`
- Purpose: KUnit coverage for ext4 timestamp decoding, specifically `ext4_decode_extra_time()` handling of signed 32-bit seconds plus ext4 “extra” epoch/nanosecond bits.
- Test data model: `struct timestamp_expectation` encodes expected `timespec64`, whether the 32-bit seconds MSB is set, whether the case is the lower or upper bound, and the raw `extra_bits` field.
- Coverage shape: `test_data[]` enumerates boundary cases from negative pre-1970 values through successive extra-second-bit epochs up to the all-extra-bits-on cases, including nanosecond decoding via `MAX_NANOSECONDS`.
- Parameterization: `KUNIT_ARRAY_PARAM(ext4_inode, test_data, timestamp_expectation_to_desc)` generates one subcase per table row; descriptions are stable human-readable strings derived from the inode timestamp documentation table mentioned in comments.
- Assertion logic: `inode_test_xtimestamp_decoding()` constructs the 32-bit base seconds with `get_32bit_time()`, calls `ext4_decode_extra_time()`, then checks both `tv_sec` and `tv_nsec` with `KUNIT_EXPECT_EQ_MSG`.
- Dependencies: uses KUnit (`<kunit/test.h>`), kernel time types, and `ext4.h`; no filesystem I/O or mount scaffolding is involved, so the test isolates pure decode behavior.
- Integration role: guards ext4 ABI-visible timestamp decoding semantics for inode timestamps, especially around 2038/extended-epoch handling where regressions would be silent but user-visible.
- Risks/study notes: this only verifies decode, not encode symmetry or on-disk inode field extraction macros; the expected values are table-driven, so if ext4 timestamp format evolves this test will need synchronized updates rather than discovering format mismatches dynamically.

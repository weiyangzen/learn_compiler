# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/assert.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/assert.h`
Purpose: assertion/logging helpers specialized for VFIO selftests. Important symbols: `VFIO_ASSERT_*` family captures lhs/rhs values and errno, `VFIO_FAIL`, `VFIO_LOG_AND_EXIT`, and `ioctl_assert`. Integration role: standardizes hard-fail behavior across library code and drivers, mapping failures to `KSFT_FAIL`. Risks/study notes: macros evaluate both operands once via temporaries, which is good; they still exit immediately, so they are for tests, not recoverable library code.

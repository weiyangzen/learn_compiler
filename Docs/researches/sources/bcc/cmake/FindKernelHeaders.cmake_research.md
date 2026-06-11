# Research: sources/bcc/cmake/FindKernelHeaders.cmake

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/cmake/FindKernelHeaders.cmake`
- Purpose: locate kernel headers matching the running kernel release.
- Important symbols/deps: `uname -r` sets `KERNEL_RELEASE`; `find_path` searches common Red Hat and Debian header roots; exports `KERNELHEADERS_INCLUDE_DIRS` and `KERNELHEADERS_FOUND`.
- Integration/risk/study: only checks a small set of layouts and selects `include/generated/uapi`; good enough for common distros, but custom kernels/container environments may fail discovery.

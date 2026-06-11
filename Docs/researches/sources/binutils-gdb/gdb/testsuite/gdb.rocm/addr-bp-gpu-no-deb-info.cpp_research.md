# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/addr-bp-gpu-no-deb-info.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/addr-bp-gpu-no-deb-info.cpp`
Minimal HIP kernel launch with no useful kernel body, intended for GPU address-breakpoint behavior when device debug info is absent. Dependencies are HIP runtime and `hipDeviceSynchronize`; risk is entirely ROCm/toolchain availability.

# Research: sources/bpftool/include/linux/build_bug.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/build_bug.h`
Userspace-friendly subset of kernel compile-time assertion helpers. It provides `BUILD_BUG_ON_ZERO`, `BUILD_BUG_ON_MSG`, `BUILD_BUG_ON`, and `BUILD_BUG`, relying on `compiletime_assert()` from `compiler.h`.

Integration role is enabling kernel-style invariants in bpftool sources/headers. Risk/study note: these macros depend on compiler extensions and are about build-time enforcement only, not runtime diagnostics.

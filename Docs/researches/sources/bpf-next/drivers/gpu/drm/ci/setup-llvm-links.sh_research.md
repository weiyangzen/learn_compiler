# Research: sources/bpf-next/drivers/gpu/drm/ci/setup-llvm-links.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/setup-llvm-links.sh`
- Purpose: normalize versioned LLVM tools into unversioned `/usr/bin/*` symlinks for kernel build scripts that expect generic names.
- Important symbols/config: links `clang`, `clang++`, `ld.lld`, `lld`, `llvm-ar`, `llvm-nm`, `llvm-objcopy`, `llvm-readelf`, `llvm-strip` from `${LLVM_VERSION}` binaries.
- Dependencies/integration/risk/study notes: consumed by DT/KUnit scripts; role is environment preparation; risk is mutating `/usr/bin` inside the container and assuming `which <tool-${LLVM_VERSION}>` succeeds.

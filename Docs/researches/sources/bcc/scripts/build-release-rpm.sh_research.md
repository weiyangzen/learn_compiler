# Research: sources/bcc/scripts/build-release-rpm.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/build-release-rpm.sh`
Creates release RPMs in a temp rpmbuild root and also downloads pinned LLVM/Clang source tarballs (`llvmver=7.0.1`). It initializes submodules, merges main-tree and `libbpf` archives into `$git_tag_latest.tar.gz`, rewrites `SPECS/bcc+clang.spec` with computed `Version`/`Release`, then runs `rpmbuild -ba`. Dependencies include `rpmbuild`, `wget`, network access to `llvm.org`, and git tag metadata from [`git-tag.sh`](sources/bcc/scripts/git-tag.sh). Risk points are hard-pinned external URLs, no checksum verification for downloaded sources, and tight coupling to the spec template format.

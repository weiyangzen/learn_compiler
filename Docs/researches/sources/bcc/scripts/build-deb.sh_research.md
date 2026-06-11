# Research: sources/bcc/scripts/build-deb.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/build-deb.sh`
Builds Debian packages from the git checkout for `test`, `nightly`, or `release` flows. It initializes submodules, sources [`scripts/git-tag.sh`](sources/bcc/scripts/git-tag.sh) for `revision/release/git_subject`, archives `HEAD` plus the `src/cc/libbpf` submodule into a merged upstream tarball, then runs `debuild` with `DEB_BUILD_OPTIONS="nocheck parallel=${PARALLEL}"`. `test` mode rewrites `/usr/local/bin/dpkg-deb` via `sudo` to force low-compression packaging and updates changelog with `dch -b`; `nightly` updates changelog without `-b`. Integration-wise this is CI packaging glue for Jenkins/buildbot/GitHub Actions; main risks are privileged writes, dependence on git state/submodules, and fragile tar merging if archive layout changes.

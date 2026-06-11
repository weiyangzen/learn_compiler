# Research: sources/bcc/.github/workflows/bcc-test.yml

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/.github/workflows/bcc-test.yml`
- Purpose: main GitHub Actions CI workflow building and testing BCC in Ubuntu and Fedora containerized environments.
- Important symbols/deps: matrix over distro, LLVM versions, build types, and `RW_ENGINE_ENABLED`; uses `paths-filter` to decide whether to rebuild docker images; runs CMake, `make`, C tests, full test suite, and uploads `critical.log`.
- Integration/risk/study: this is the highest-impact CI integration file; it relies on privileged Docker, host kernel mounts, `script` for pseudo-TTY, and environment-variable expansion inside nested shell quoting, so portability/debuggability are the main pain points.

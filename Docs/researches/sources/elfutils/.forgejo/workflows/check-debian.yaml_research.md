# Research: sources/elfutils/.forgejo/workflows/check-debian.yaml

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/.forgejo/workflows/check-debian.yaml`
Purpose: Forgejo CI workflow for Debian-based build/test coverage on pull requests. It bootstraps packages, clones the PR ref, runs `autoreconf`, `configure`, `make`, `make check`, `make distcheck`, then reruns tests with valgrind and UBSan enabled.

Dependencies: Debian runner image, apt package set, autotools project layout, and `tests/test-suite.log` for failure surfacing. Integration role: exercises the full autotools build and distribution flow plus sanitizer/valgrind modes.

Risks/study notes: package install list is large and version-sensitive; CI breakage can come from distro churn as much as source changes. `make check || (cat ...; false)` is the main diagnostic hook.

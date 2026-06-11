# Research: sources/bcc/scripts/build-rpm.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/build-rpm.sh`
General RPM builder, similar to the release script but using `llvmver=3.7.1` and a different spec (`SPECS/bcc.spec`). It conditionally installs Python cachetools packages based on `VERSION_ID`, archives the repo plus `libbpf`, patches `Version`/`Release`, and runs `rpmbuild $RPM_WITH_OPTS`. Integration role is CI/test packaging for RPM distros. Risks are distro-version assumptions (`os-release` in cwd, numeric compare on `VERSION_ID`), `sudo dnf install` side effects, and dependence on spec placeholders matching the `sed` expressions.

# Research: sources/elfutils/.forgejo/workflows/check-fedora.yaml

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/.forgejo/workflows/check-fedora.yaml`
Purpose: Fedora counterpart to the Debian workflow. It performs build/test plus `make rpmbuild`, with a disabled helgrind/thread-safety stage documented inline.

Dependencies: Fedora runner, `yum`, RPM toolchain, autotools, and similar test-suite logging. Integration role: validates Fedora packaging and catches distro-specific dependency/build issues.

Risks/study notes: the commented helgrind block documents known instability in containerized runs; that is useful provenance if thread-safety testing is revived. Like the Debian workflow, infra drift is a real failure mode.

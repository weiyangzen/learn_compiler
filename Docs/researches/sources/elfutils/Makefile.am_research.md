# Research: sources/elfutils/Makefile.am

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/Makefile.am`
Purpose: top-level automake file for elfutils. It declares subdirectories, distributed artifacts, distcheck/rpmbuild targets, and optional coverage generation under `GCOV`.

Dependencies: `config/eu.am`, autotools variables, lcov/genhtml toolchain, and the project’s subdir structure. Integration role: central build orchestration for library, tools, docs, tests, RPM packaging, and coverage.

Risks/study notes: coverage logic carries compatibility branching via `LCOV_OLD` and multiple `--prefix` paths to normalize source/build roots. `.NOTPARALLEL` at the end is globally significant and can hide latent parallel-build issues.

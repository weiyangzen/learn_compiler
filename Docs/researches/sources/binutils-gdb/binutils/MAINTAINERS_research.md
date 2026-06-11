# Research: sources/binutils-gdb/binutils/MAINTAINERS

Source group: `group-000154-aadc342d3636`
Grouped report: `Docs/researches/groups/group-000154-aadc342d3636_research.md`

## `sources/binutils-gdb/binutils/MAINTAINERS`
- Purpose: governance file for Binutils/GDB shared tree maintenance, patch routing, approval policy, copyright handling, and branch procedure; not executable, but it controls how source/build changes are expected to flow.
- Important configuration/policy: blanket write privileges, per-architecture maintainers, special routing for top-level `config.guess`/`config.sub`, libiberty patches via GCC lists, testsuite approval rules, branch naming/tagging conventions, and explicit LLM-generated patch restrictions.
- Integration role: affects contribution workflow for files in this subset, especially build-system files (`Makefile.am`, `aclocal.m4`) and target-specific code ownership.
- Risks/study notes: policy is operationally significant for anyone modifying generated build files or target code; note the split between Binutils-owned configure machinery and GNU config-owned scripts, plus the current prohibition on non-trivial LLM-generated contributions.

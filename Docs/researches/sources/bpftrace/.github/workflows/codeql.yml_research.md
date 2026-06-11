# Research: sources/bpftrace/.github/workflows/codeql.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/codeql.yml`
- Purpose: Runs scheduled/on-push CodeQL for both Python and C++.
- Important symbols/configuration: Matrix on `language: [python, cpp]`, custom config file, explicit configure/build steps for C++.
- Dependencies/integration: Uses GitHub CodeQL actions and repo `codeql-config.yml`.
- Risks and study notes: C++ analysis builds via Nix in a separate build dir; recursive submodules are checked out.

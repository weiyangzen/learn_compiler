# Research: sources/bpftrace/.github/include/ci.py

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/include/ci.py`
- Purpose: Main CI orchestrator script for configure/build/test/fuzz workflows under Nix.
- Important symbols/configuration: Env-driven knobs (`NIX_TARGET`, `RUN_TESTS`, `BUILD_ASAN`, etc.), `shell()`, `configure()`, `build()`, `test_one()`, `run_with_kernel()`, `fuzz()`, `test()`, `main()`.
- Dependencies/integration: Wraps `nix develop`, optional `sudo`, optional `vmtest`, and repo-local test scripts; used directly by `ci.yml`.
- Risks and study notes: Environment is intentionally scrubbed before invoking commands inside Nix; root escalation preserves only selected vars; output folding behavior differs in CI vs local runs.

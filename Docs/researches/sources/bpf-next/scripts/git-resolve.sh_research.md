# Research: sources/bpf-next/scripts/git-resolve.sh

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/git-resolve.sh`
- Purpose: resolves a short Git commit ID to a full SHA-1, optionally disambiguating by subject or searching by subject in `--force` mode.
- Important symbols: `convert_to_grep_pattern()` escapes a subject and turns literal `...` into a wildcard regex; `git_resolve_commit()` does the actual resolution; `run_selftest()` codifies expected behavior.
- Dependencies/integration: requires Git and assumes repository history availability. The optional subject is parsed from remaining command-line text, including loose stripping of `("...")`.
- Risks/study notes: subject parsing and escaping are shell/sed-heavy and intentionally permissive. `--force` searches only a limited recent window (`git log ... -10`), so it is a heuristic fallback rather than a guaranteed resolver.

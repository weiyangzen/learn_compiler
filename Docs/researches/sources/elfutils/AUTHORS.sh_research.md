# Research: sources/elfutils/AUTHORS.sh

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/AUTHORS.sh`
Purpose: generates an AUTHORS list from git history using canonicalized names from `.mailmap`. It supports full history or an optional revision range argument.

Dependencies: `git shortlog`, `sed`, `cut`, `sort`, `uniq`. Integration role: release/metadata maintenance script rather than build logic.

Risks/study notes: output depends on repository history and mailmap cleanliness. The `cut -b8-` assumption is format-sensitive to `git shortlog -s`.

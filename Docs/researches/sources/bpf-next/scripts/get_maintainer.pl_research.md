# Research: sources/bpf-next/scripts/get_maintainer.pl

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/get_maintainer.pl`
- Purpose: maintainer-discovery tool for patches or files, combining MAINTAINERS pattern matching with optional VCS history, blame, mailmap, keyword scanning, and interactive selection.
- Important subsystems:
  - MAINTAINERS parsing into `@typevalue`, including `F/X` pattern normalization and `K` keyword collection.
  - Patch/file parsing to collect touched files, `Fixes:` commits, blame ranges, and inline keywords.
  - VCS abstraction for git and hg (`%VCS_cmds_*`) to mine authors/signers/blame.
  - Email normalization/deduplication, RFC822 validation, and `.mailmap` support.
  - Self-test mode for MAINTAINERS quality checks.
- Dependencies/config: large set of CLI flags; can read `.get_maintainer.conf` and `.get_maintainer.ignore`; expects to run inside or against a kernel tree unless `--no-tree`-style settings are used.
- Integration role: developer workflow script for CC list generation and metadata lookup.
- Risks/study notes: it is heavily heuristic and regex-driven. Output can vary significantly with repo state, VCS availability, config files, and patch formatting. The script is large enough that studying it is easiest by following the main data flow: parse inputs -> match sections -> enrich with VCS -> format output.

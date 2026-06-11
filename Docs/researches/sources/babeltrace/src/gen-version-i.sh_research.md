# Research: sources/babeltrace/src/gen-version-i.sh

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/gen-version-i.sh`
- Purpose: build helper script that generates `common/version.i` from git state plus extra version metadata files.
- Important symbols/configuration: environment inputs `TOP_SRCDIR`, `ENABLE_GIT_VERSION`, optional `GREP`/`SED`; output macros `BT_VERSION_GIT`, `BT_VERSION_EXTRA_NAME`, `BT_VERSION_EXTRA_DESCRIPTION`, `BT_VERSION_EXTRA_PATCHES`.
- Dependencies: shell, `git`, `grep`, `sed`, `ls`, source-tree files under `version/` and `include/version.i`.
- Integration role: feeds version macros later exposed by library APIs in `lib/babeltrace2.c`; also keeps rebuild churn down by only replacing `common/version.i` when contents change.
- Risks: extra metadata sanitization is simple regex replacement; `ls`-based patch enumeration is order- and locale-sensitive unless the environment is controlled; git version generation is skipped outside a repo or when disabled.
- Study notes: release detection is explicit: clean tree plus exact `v*` tag forces `BT_VERSION_GIT` to empty.

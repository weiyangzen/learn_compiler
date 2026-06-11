# Research: sources/binutils-gdb/multilib.am

Source group: `group-000531-1783ae7ceaff`
Grouped report: `Docs/researches/groups/group-000531-1783ae7ceaff_research.md`

## `sources/binutils-gdb/multilib.am`
- Purpose: shared Automake fragment for multilib recursion targets.
- Important symbols/configuration: default variables `MULTISRCTOP`, `MULTIBUILDTOP`, `MULTIDIRS`, `MULTISUBDIR`, `MULTIDO`, `MULTICLEAN`; targets `all-multi`, `install-multi`, `mostlyclean-multi`, `clean-multi`, `distclean-multi`, `maintainer-clean-multi`.
- Dependencies/integration: relies on callers defining `MULTIDO`/`MULTICLEAN` command wrappers; hooks multilib behavior into Automake’s `*-local` targets and preserves GNU Make jobserver support by keeping an explicit `$(MAKE)` token in comments.
- Risks/study notes: if the embedding makefile does not provide meaningful `MULTIDO`/`MULTICLEAN`, these targets degrade to `true`; this is build-graph glue, not a standalone build script.

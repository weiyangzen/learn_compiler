# Research: sources/bcc/scripts/build-deb.sh.in

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/build-deb.sh.in`
Template variant for Debian packaging, likely used from a configured/exported source tree rather than a live git repo. It copies the current tree into a temp `bcc/` dir, makes `bcc_@REVISION_LAST@.orig.tar.gz`, and runs `debuild` with tests disabled and configurable parallelism. Dependencies are just `debuild` and the configured `@REVISION_LAST@` substitution. Study note: this is much simpler than `build-deb.sh` because it avoids git metadata and explicit submodule archiving, so it assumes the tree is already complete.

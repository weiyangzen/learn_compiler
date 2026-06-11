# Research: sources/bpftrace/scripts/create-assets.sh

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/create-assets.sh`
Purpose: build release artifacts: tool archive, manpage archive, AppImage, and combined binary/tools/man bundle. Important symbols/config: `OUT`, `TMP`, `ZSTDFLAGS=-19`, colored `err()`/`info()`, `nix build .?submodules=1#appimage`, tar/gzip/zstd/xz packaging. Dependencies/integration: release pipeline script; needs `tools/`, `man/`, `zstd`, `asciidoctor`, `nix`, and a `result` symlink from Nix build. Risks/study notes: typo “assert dir”; copies `./result` directly, so semantics depend on Nix output shape; little cleanup on partial failure because `set -e` aborts before final `rm -rf`.

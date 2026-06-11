# Research: sources/bpf-next/tools/perf/perf-archive.sh

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/perf-archive.sh`
Purpose: archives build-id referenced debug files for later offline `perf report`, optionally bundling `perf.data`; also supports unpacking.

Important symbols/configuration:
- Modes: default archive symbols, `--all` archive symbols plus `perf.data`, `--unpack` restore tarballs.
- Optional `--exclude-buildids <file>` filters out listed build IDs before packaging.
- Uses `perf buildid-list -i <data> --with-hits` to generate a manifest, then tars the referenced build-id tree entries.

Dependencies:
- External `perf` subcommands, `tar`, `find`, `readlink`, `mktemp`, shell regex/process substitution.
- Uses `PERF_BUILDID_DIR` if set, else `~/.debug/`.

Integration role:
- User-facing helper script invoked as `perf archive` via external dashed command resolution.

Risks:
- Unpack path is interactive and can overwrite current-directory files.
- Unquoted variable usage is common.
- Build-id exclusion logic depends on precise `perf buildid-list` output format.

Study notes:
- The manifest stores both `.build-id/...` symlink paths and resolved target paths so the build-id cache structure can be recreated.

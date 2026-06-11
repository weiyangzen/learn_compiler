# Research: sources/bpf-next/tools/perf/tests/shell/buildid.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/buildid.sh`
- Purpose: end-to-end test of build-id cache add/remove/purge behavior for ELF and optional PE binaries.
- Important symbols/config: builds SHA1/MD5 test binaries from inline C, optionally uses existing `pe-file.exe`, derives build-id via `readelf` or PE `.buildid` extraction, then validates `.build-id` symlink/cache layout, `buildid-cache -l`, `buildid-list`, `buildid-cache -r`, `-p`, and `record --buildid-all`.
- Dependencies/integration: external toolchain (`cc`, `readelf`, `objcopy`, optionally `wine`), build-id cache layout, and the PE test artifact.
- Risks/study notes: a binary-tooling test with many host assumptions; the PE path is especially brittle and gated carefully.

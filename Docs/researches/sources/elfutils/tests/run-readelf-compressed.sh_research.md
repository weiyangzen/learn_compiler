# Research: sources/elfutils/tests/run-readelf-compressed.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-compressed.sh`
Purpose: bzip2 analog of the zstd compressed-input test.

Important symbols/configuration: gated by `#define USE_BZLIB`; compresses `hello_i386.ko` to `.bz2` and diffs `readelf -a` output pre/post compression.

Dependencies/integration: depends on bzip2 support, external `bzip2`, `src/readelf`, and the same fixture. It covers another compressed-input path.

Risks/study notes: same structure and risks as the zstd test. The value is in codec-specific decompression plumbing.

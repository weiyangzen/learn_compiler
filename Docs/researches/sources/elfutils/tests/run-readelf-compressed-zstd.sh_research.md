# Research: sources/elfutils/tests/run-readelf-compressed-zstd.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-compressed-zstd.sh`
Purpose: checks transparent reading of externally zstd-compressed ELF input by comparing `readelf -a` output before and after compression.

Important symbols/configuration: gated by `#define USE_ZSTD` in `config.h`; compresses `hello_i386.ko` to `.zst`, runs `readelf`, then `diff -u`s outputs.

Dependencies/integration: depends on zstd support in elfutils, external `zstd`, `src/readelf`, and a kernel-module fixture. Integration role is compressed-input handling.

Risks/study notes: relies on external compressor availability and deterministic readelf output. No golden output; equivalence is the whole test.

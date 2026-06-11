# Research: sources/elfutils/tests/run-srcfiles-self.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-srcfiles-self.sh`
Purpose: end-to-end self-test for the `srcfiles` tool, including direct binary scanning, PID mode, `--null`/`--verbose`/`-c` combinations, optional zip output, and optional debuginfod-backed source retrieval. Important symbols/configuration: sources `debuginfod-subr.sh`, uses `get_ports`, `wait_ready*`, `DEBUGINFOD_URLS`, `DEBUGINFOD_CACHE_PATH`, `SRC_NAME=srcfiles.cxx`, and conditionally enables zip tests if `--help` mentions `zip` and `unzip` exists. Dependencies are `srcfiles`, optional `debuginfod`, `unzip`, self binary `${abs_top_builddir}/src/srcfiles`, and shell utilities like `find`, `diff`. Integration role: broad CLI-contract and integration test bridging DWARF source-file enumeration, archive emission, and debuginfod fetching. Risks/study notes: feature-gated by optional libarchive/debuginfod support; networked/local server orchestration makes it more environment-sensitive than most scripts.

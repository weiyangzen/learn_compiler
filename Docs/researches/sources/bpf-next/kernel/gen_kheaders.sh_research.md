# Research: sources/bpf-next/kernel/gen_kheaders.sh

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/gen_kheaders.sh`
Build script for `CONFIG_IKHEADERS`: emits a make-style dependency file, stages source/object header lists into a temp tree, strips block comments except SPDX lines via parallel Perl, then archives the result with normalized ownership/mode/sort/mtime for reproducibility. Inputs are `tarfile`, source/object lists, and optional timestamp; dependencies include environment-provided `srctree`, `TAR`, and `XZ`. Risks are shell/env sensitivity and comment stripping that is deliberately textual rather than syntax-aware.

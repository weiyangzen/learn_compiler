# Research: sources/bpf-next/tools/testing/rbtree/Makefile

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/rbtree/Makefile`
Purpose: build recipe for userspace red-black tree and interval-tree test binaries. Important configuration is `TARGETS`, shared `OFILES`, dependency headers/sources from `../../../include` and `../../../lib`, inclusion of `../shared/shared.mk`, and conditional `-DCONFIG_INTERVAL_TREE_SPAN_ITER`. Integration role: compiles kernel tree libraries plus local shims into standalone tests; risk is build fragility from direct relative references into kernel headers/libs. Study note: `clean` still removes some radix-tree-generated artifacts, hinting reuse of a shared test build environment.

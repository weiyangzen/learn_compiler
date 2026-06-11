# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning_devmap_reuse.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning_devmap_reuse.c`
- Purpose: regression test for pinned devmap reuse semantics when pin targets are swapped underneath a previously loaded object.
- Key symbols/config: loads `test_pinning_devmap` twice, destroys the first skeleton to prove refcount safety, swaps `/sys/fs/bpf/pinmap1` and `pinmap2` with `renameat2(..., RENAME_EXCHANGE)`, then expects a third load to fail.
- Dependencies/integration: `test_pinning_devmap.skel.h`, kernel pinning/reuse behavior encoded in the skeleton's map definitions.
- Risks/study notes: relies on existing pinned paths established by the BPF object; good file for studying how devmap identity is tied to pin-path content, not just filenames.

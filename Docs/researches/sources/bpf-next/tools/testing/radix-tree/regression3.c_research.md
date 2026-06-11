# Research: sources/bpf-next/tools/testing/radix-tree/regression3.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/regression3.c`
Purpose: checks iterator retry/resume correctness for tagged and untagged radix-tree iteration after concurrent structural changes. Key symbols are `regression3_test()`, `radix_tree_for_each_tagged`, `radix_tree_for_each_slot`, `radix_tree_iter_retry()`, and `radix_tree_iter_resume()`. Integration role: forces iterator state resets while mutating the tree so chunk-size/cached-tag bugs surface as crashes or incorrect traversal; risk is strong dependence on iterator helper contracts rather than public lookup APIs. Study note: the file tests both retry and resume paths because the historical bug involved stale iterator cache state.

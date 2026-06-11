# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-update-alignments.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-update-alignments.cpp`
Walks legacy field classes and recomputes effective alignments after metadata construction, especially for structs and array/sequence containers. `set_alignments()` propagates maximum member alignment for structs and forces array/sequence alignment to equal element alignment, matching the CTF rule that even zero-length arrays still impose element alignment. Integration-wise this pass prepares decoding semantics after parsing/resolution; study note: variants recurse into options but do not update their own alignment from children here.

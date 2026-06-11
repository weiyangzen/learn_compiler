# Research: sources/bpf-next/include/net/net_trackers.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/net_trackers.h`
Purpose: config-dependent typedefs for netdevice and netns reference trackers. Key symbols are `netdevice_tracker` and `netns_tracker`, either real `ref_tracker *` or empty structs. Integration role is lightweight portability glue used by objects that optionally participate in refcount debugging. Study note: code using these types must tolerate them being zero-sized placeholders.

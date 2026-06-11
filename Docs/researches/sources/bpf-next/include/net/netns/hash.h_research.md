# Research: sources/bpf-next/include/net/netns/hash.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/hash.h`
A tiny helper exposing `net->hash_mix` through `net_hash_mix()`. Its role is just making namespace-specific hash seeding available to callers.

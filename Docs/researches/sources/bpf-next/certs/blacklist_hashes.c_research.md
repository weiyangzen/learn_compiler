# Research: sources/bpf-next/certs/blacklist_hashes.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/blacklist_hashes.c`
Wrapper translation unit that materializes `blacklist_hashes[]` by including the generated `blacklist_hash_list` file. Its integration role is purely build-time data plumbing; the main risk is that correctness depends entirely on the generator and AWK validator producing a NULL-terminated initializer list.

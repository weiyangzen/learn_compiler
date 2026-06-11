# Research: sources/bpf-next/certs/blacklist.h

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/certs/blacklist.h`
Tiny shared header exposing the generated `blacklist_hashes[]` array and pulling in PKCS#7/kernel error declarations needed by blacklist consumers. It has no logic, but it is the only interface tying generated blacklist data to `blacklist.c`.

# Research: sources/bpf-next/include/net/netlabel.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netlabel.h`
A large public API for NetLabel, covering management protocol constants, audit state, LSM security attribute/cache/category structures, CALIPSO ops registration, and many config-gated helpers for mapping, socket/skbuff labeling, and cache management. The main study risks are ownership encoded in `netlbl_lsm_secattr.flags`, the sparse linked-list category bitmap format, and the many `CONFIG_NETLABEL` stubs that silently turn operations into `-ENOSYS`, no-ops, or benign defaults.

# Research: sources/bpftrace/src/stdlib/include/linux/socket.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/linux/socket.h`
Purpose: small Linux socket UAPI fragment. Important symbols: `_K_SS_MAXSIZE`, `__kernel_sa_family_t`, `__kernel_sockaddr_storage`, and socket buffer/rehash flags (`SOCK_*`). Dependencies: none beyond builtin integer types already in scope. Integration role: supplies socket family/alignment definitions for BPF-side C programs that include Linux networking types. Risks/study notes: `__kernel_sockaddr_storage` relies on anonymous union/struct layout to match kernel ABI; changes here would affect struct size/alignment assumptions.

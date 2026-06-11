# Research: sources/bpftrace/cmake/FindLibPcap.cmake

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/cmake/FindLibPcap.cmake`
- Purpose: Finds `libpcap`.
- Important symbols/configuration: `LIBPCAP_INCLUDE_DIRS`, `LIBPCAP_LIBRARIES`.
- Dependencies/integration: Optional, gated by `ENABLE_SKB_OUTPUT`.
- Risks and study notes: Uses broad standard path guesses plus env vars.

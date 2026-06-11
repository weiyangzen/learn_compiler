# Research: sources/bpf-next/fs/afs/vl_list.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/vl_list.c`
- Purpose: allocates VL server objects/lists and parses DNS resolver payloads into live VL server topology.
- Important symbols/configuration: `afs_alloc_vlserver()`, `afs_alloc_vlserver_list()`, `afs_extract_vlserver_list()`, `afs_extract_vl_addrs()`, little-endian helper `afs_extract_le16()`.
- Dependencies: DNS payload structs/constants from the resolver interface, address merge helpers, per-cell prior VL server list reuse, and RCU replacement of `vlserver->addresses`.
- Integration role: converts external DNS/NSS results into ordered `afs_vlserver_list` objects that the VL client and probe logic can consume.
- Risks: payload parsing is strict and dumps hex on malformed non-ENOMEM failures; protocol must be UDP/unspecified; address extraction must advance the buffer correctly even when later skipping a server; previous VL records are reused by name+port only.
- Study notes: good place to understand how DNS-sourced topology enters the subsystem before active probing.

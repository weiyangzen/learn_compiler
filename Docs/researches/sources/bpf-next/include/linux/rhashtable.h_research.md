# Research: sources/bpf-next/include/linux/rhashtable.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/rhashtable.h`
Purpose: full inline-heavy API for the kernel’s resizable concurrent hash table and hash-list table. Important content includes bucket-table layout, nulls-marker handling, lock-bit bucket protocol, hash computation helpers, load-factor heuristics, walk APIs, iteration macros, and fast-path inline implementations of lookup/insert/remove/replace operations for both `rhashtable` and `rhltable`. Integration role is performance-critical infrastructure used across networking and core kernel code, balancing RCU lookups with per-bucket bit locks and asynchronous resize work. Risks are substantial: callers must honor RCU requirements, parameter misconfiguration can break hashing/comparison, and the inline algorithms depend on subtle pointer tagging and memory-ordering rules.

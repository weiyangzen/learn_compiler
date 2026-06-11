# Research: sources/bpf-next/drivers/md/persistent-data/dm-transaction-manager.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/dm-transaction-manager.h`
- Purpose: public transaction-manager API and usage model.
- Important symbols/configuration: lifecycle APIs, 2-phase commit contract, writeable block acquisition (`new_block`, `shadow_block`), read lock, direct refcount adjustments, non-blocking clone support, run-coalescing helper, and constructors that create/open a transaction manager with a self-managed metadata space map.
- Dependencies: built on `dm-block-manager.h`; interacts with abstract `dm_space_map`.
- Integration role: this is the main entry point for persistent metadata clients; it centralizes all mutating access so upper layers never manipulate block-manager writes directly.
- Risks: comments explicitly forbid certain clone operations and warn that callers must not touch the original block after shadowing. Correctness depends on callers respecting the 2-phase commit discipline around superblock updates.
- Study notes: this header is the best high-level map of the subsystem: block manager for IO/locking, space map for allocation/refcounts, transaction manager for immutability and commit orchestration.

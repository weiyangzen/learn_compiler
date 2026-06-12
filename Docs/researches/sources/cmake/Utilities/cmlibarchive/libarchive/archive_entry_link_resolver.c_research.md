# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_link_resolver.c

## Purpose
This file implements libarchive's hardlink resolution state machine. It decides, based on archive format strategy, which linked file instances should carry file bodies and which should be converted into hardlink references.

## Important APIs/Data Structures
`struct archive_entry_linkresolver` owns a hash table of `struct links_entry` nodes keyed by `(dev, ino)`. Each node stores a canonical cloned entry, an optional deferred original entry, a remaining-link count, and bucket linkage. Public APIs are `archive_entry_linkresolver_new`, `archive_entry_linkresolver_set_strategy`, `archive_entry_linkresolver_free`, `archive_entry_linkify`, and `archive_entry_partial_links`.

## Control Flow
`archive_entry_linkresolver_set_strategy()` maps archive format codes to one of four strategies: tar-like, mtree-like, old-cpio-like, or new-cpio-like. `archive_entry_linkify()` is the main state machine. Single-link files and non-hardlinkable file types pass through untouched. Tar mode stores the first occurrence as canonical and rewrites later entries as hardlinks with no size. Mtree mode similarly links later entries but keeps size semantics different from tar. Old cpio returns entries unchanged. New cpio defers the first seen link, returns earlier entries as hardlinks when later ones arrive, and emits the final data-bearing entry only once all links are observed or the resolver is drained. Internally, `find_entry`, `insert_entry`, `next_entry`, and `grow_hash` manage the hash table and deferred cleanup.

## Dependencies
The implementation depends on `archive.h` format constants and `archive_entry.h` metadata APIs such as pathname, nlink, dev, ino, size, and hardlink setters.

## Integration Points
Archive writers use this component between metadata discovery and format emission. It is especially important for cpio and tar families, whose link-body conventions differ.

## Risks
Correctness depends on reliable `nlink`, `dev`, and inode values. If `nlink` is zero or identifiers are unset, cache entries can persist indefinitely or linking can be missed. The hash key is a simple xor of device and inode; collisions are handled, but bad input distributions can still stress bucket chains.

## Test/Build Signals
The strongest signals are behavioral tests for all four strategies, especially multi-link sequences and resolver draining with `archive_entry_linkify(NULL)` or `archive_entry_partial_links()`. Memory-safety coverage should include repeated insert/remove and hash growth.

# Research: sources/bpf-next/fs/verity/read_metadata.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/read_metadata.c`
Purpose: implements `FS_IOC_READ_VERITY_METADATA`, allowing userspace to read the Merkle tree, descriptor, or builtin signature of a verity file.

- Important symbols: `fsverity_read_merkle_tree()` streams requested Merkle tree bytes page by page through `->read_merkle_tree_page` and optional `->readahead_merkle_tree`; `fsverity_read_descriptor()` strips builtin signature exposure from the descriptor view; `fsverity_read_signature()` returns only the builtin signature; `fsverity_ioctl_read_metadata()` validates arguments and dispatches by `metadata_type`.
- Dependencies: cached `fsverity_info`, descriptor loading from `open.c`, backing-dev/page APIs, and user-copy helpers.
- Integration role: metadata export path for tooling, without requiring userspace to know filesystem-specific storage formats.
- Risks: must bound `offset + length`, cap return size to `INT_MAX`, and tolerate signals mid-copy. Descriptor and signature reads re-fetch the descriptor each time rather than relying on cached copies.
- Study notes: this file highlights a clean abstraction boundary: Merkle tree bytes come from filesystem callbacks, while descriptor/signature bytes come from the descriptor blob parser.

# Research: sources/bpf-next/fs/ntfs/aops.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/ntfs/aops.c`
Defines NTFS address-space operations for folio reads, readahead, writeback, block mapping, and swapfile activation, using iomap for the normal non-resident case. Important functions are `ntfs_read_folio()`, `ntfs_iomap_read_end_io()`, `ntfs_bmap()`, `ntfs_readahead()`, `ntfs_writepages()`, `ntfs_swap_activate()`, and the exported `ntfs_aops` / `ntfs_mft_aops`. Dependencies include NTFS inode/volume state (`initialized_size`, runlist translation, encryption/compression flags), iomap read/write helpers, and filesystem-specific compressed-read / MFT-writeback helpers declared elsewhere. Integration role is the page-cache and bio-facing layer that bridges NTFS extent mapping into generic kernel MM and block I/O paths. Main risks are special-case handling for encrypted/compressed/non-resident attributes, the hole/error ambiguity of `bmap()`, initialized-size zeroing in end-io, and consistency assumptions around runlist lookup under locking.

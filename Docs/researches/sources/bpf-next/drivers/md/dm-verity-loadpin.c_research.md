# Research: sources/bpf-next/drivers/md/dm-verity-loadpin.c

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-verity-loadpin.c`
- Purpose: bridges dm-verity with LoadPin trust decisions by declaring a block device trusted only if it is backed by a single-target dm-verity device with an approved root digest and strict failure mode.
- Important symbols/configuration: global `dm_verity_loadpin_trusted_root_digests` list; `is_trusted_verity_target()` checks target type, allowed verity modes (`EIO`, `RESTART`, `PANIC`), then matches copied root digest against the trusted list; `dm_verity_loadpin_is_bdev_trusted()` resolves a `block_device` to its live DM table and applies that predicate.
- Dependencies: `dm-verity.h` exported helpers `dm_is_verity_target()`, `dm_verity_get_mode()`, `dm_verity_get_root_digest()`, plus DM core table/device APIs.
- Integration role: security-side consumer of dm-verity metadata, intended for LSM/loadpin decisions rather than I/O path work.
- Risks: trust is entirely list-based; if the trusted digest list is empty everything is untrusted. Only single-target tables qualify. Root digest is heap-copied and must be freed, which this code does correctly.
- Study notes: small file; the key takeaway is what “trusted” means here: target type + failure mode + root-digest whitelist.

# Research: sources/bpf-next/security/apparmor/include/policy_unpack.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/policy_unpack.h`
Purpose: packed-policy loading/unpacking API and raw-load-data lifetime model.

Important symbols/configuration: `struct aa_loaddata` holds raw/compressed payload, revision, ABI, hash, dentries, and dual refcounts (`count` for fs/inode users, `pcount` for profiles); `struct aa_ext` is the unpack cursor; raw-data dent index enum defines export tree layout.

Dependencies/integration: consumed by load/replace/remove paths and raw-data apparmorfs export.

Risks: dual refcount model is subtle; comments explicitly state list membership is not a refcount, so callers must hold `ns->lock` while walking `rawdata_list`.

Study notes: raw payload may be stored compressed or uncompressed; export code decides whether decompression is needed.

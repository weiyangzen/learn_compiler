# Research: sources/bpf-next/fs/ntfs/object_id.h

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/object_id.h`
Purpose: small public header for object ID index support.

Important symbols:
- `objid_index_name[]`.
- `ntfs_delete_object_id_index()`.

Integration role:
- Included where unlink/delete flows need to remove `$ObjId` entries.

Study notes:
- No creation/update API is exposed here in the visible subset.

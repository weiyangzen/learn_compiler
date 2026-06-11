# Research: sources/bpf-next/fs/orangefs/orangefs-bufmap.h

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-bufmap.h`
- Purpose: public interface for the bufmap subsystem.
- Important symbols: initialization/finalization APIs, slot get/put APIs, and iov iterator copy helpers.
- Dependencies: consumers in file I/O, readdir, and device request code.
- Integration role: narrow abstraction boundary over shared-memory buffer management.
- Risks: header exposes no ownership/threading semantics; callers must know lifecycle constraints from implementation.
- Study notes: readdir uses a separate slot namespace from normal read/write bufmap slots.

# Research: sources/bcc/src/cc/table_storage.h

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/table_storage.h`
- Purpose: public declarations for path-keyed table storage and iterator API.
- Important symbols: `Path`, `TableStorage`, nested forward iterator, `fake_fd_map_def`, factory functions `createSharedTableStorage()` and `createBpfFsTableStorage()`.
- Dependencies/config: uses `TableDesc`, STL containers, and Clang forward declarations indirectly through visitors.
- Integration role: common contract for table discovery, insertion, deletion, prefix deletion, and type visitation.
- Risks/study notes: `Path` is simple string concatenation with `/`; no normalization logic is visible, so path construction rules are caller-sensitive.

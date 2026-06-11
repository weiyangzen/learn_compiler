# Research: sources/babeltrace/src/plugins/ctf/fs-src/data-stream-file.cpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/data-stream-file.cpp`
- Purpose: implements file-backed CTF data stream access and index construction for `src.ctf.fs`. It maps packets from stream files, builds packet indexes from LTTng `.idx` files or by scanning packet headers, and exposes a `ctf::src::fs::Medium` used by the generic CTF reader.
- Important symbols: `getFileSize()`, `ctf_fs_ds_file_info`, `ds_file_mmap()/ds_file_munmap()`, `ctf_fs_ds_index::updateOffsetsInStream()`, `build_index_from_idx_file()`, `build_index_from_stream_file()`, `ctf_fs_ds_file_create()`, `ctf_fs_ds_file_build_index()`, `ctf::src::fs::Medium::buf()`.
- Dependencies/config: uses `bt2c::DataLen` heavily to keep byte/bit lengths explicit; relies on `bt_mmap` alignment helpers, GLib mapped files for `.idx`, `lttng-index.hpp` ABI structs, and `ctf::src::readPktProps()` to discover packet size, stream class, clock snapshots, and stream ID.
- Integration role: this is the bridge between raw stream files and the shared CTF decoding pipeline. `fs.cpp` builds `ctf_fs_ds_index` objects here, then message iterators consume the same files through `Medium::buf()`.
- Risks: `.idx` parsing assumes version-major `1`, rejects partial/misaligned files, and explicitly notes a 4 GB limit on 32-bit GLib mappings; `ctf_fs_ds_index_entry::path` is a weak C string pointer, so lifetime depends on owning `ctf_fs_ds_file_info`; `Medium::buf()` opens a fresh `ctf_fs_ds_file` for each call, so correctness depends on cheap reopen plus RAII cleanup.
- Study notes: the key invariant is that index entries define a logical stream offset (`offsetInStream`) separate from file offset (`offsetInFile`), allowing merged multi-file streams to be read as one contiguous medium.

# Research: sources/binutils-gdb/binutils/resres.c

Source group: `group-000162-12f4bb094aea`
Grouped report: `Docs/researches/groups/group-000162-12f4bb094aea_research.md`

## `sources/binutils-gdb/binutils/resres.c`
- Purpose: read and write Win32 binary `.res` files using the shared `windres` resource model.
- Important symbols: `read_res_file()`, `write_res_file()`, recursive `write_res_directory()`, `write_res_resource()`, `write_res_bin()`, header/id helpers `write_res_header()`/`write_res_id()`/`write_res_info()`, readers `read_res_data_hdr()`/`read_res_id()`/`read_unistring()`, and format probes `probe_binary()`/`skip_null_resource()`.
- Dependencies: BFD opened as binary via `windres_open_as_binary()`, common resource codec in `resbin.c`, endian helpers in `windres_bfd`, and directory insertion helpers reimplemented locally in `res_add_resource()`/`res_append_resource()`.
- Integration role: `.res` backend parallel to `rescoff.c`, used when `windres` is converting to or from standalone resource-object files instead of PE sections or RC text.
- Risks and study notes: file-level FIXME says cross builds are incorrect because `.res` handling still assumes host-compatible integer layout/swapping; parser and writer use global static `resources`/`filename`; endianness is guessed from the null-resource header and flipped if probing fails; resource payloads are read into buffers that parsed objects may reference directly.

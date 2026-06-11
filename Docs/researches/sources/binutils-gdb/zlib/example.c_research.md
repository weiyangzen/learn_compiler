# Research: sources/binutils-gdb/zlib/example.c

Source group: `group-000671-fd87fca09634`
Grouped report: `Docs/researches/groups/group-000671-fd87fca09634_research.md`

## `sources/binutils-gdb/zlib/example.c`
- Purpose: legacy end-to-end usage example and smoke-test program for the public zlib API, covering simple compress/uncompress, `gz*` file I/O, streaming `deflate`/`inflate`, flush behavior, sync recovery, and preset dictionaries.
- Important symbols/configuration: `CHECK_ERR` aborts on non-`Z_OK`; shared fixtures are `hello`, `dictionary`, and `dictId`; test entry points are `test_compress`, `test_gzio`, `test_deflate`, `test_inflate`, `test_large_deflate`, `test_large_inflate`, `test_flush`, `test_sync`, `test_dict_deflate`, and `test_dict_inflate`.
- Dependencies: uses only public `zlib.h` APIs plus libc I/O/string/allocation; conditional path for `NO_GZCOMPRESS`.
- Integration role: demonstrates supported call sequences and edge conditions the library is expected to handle, especially tiny-buffer streaming, `deflateParams()` strategy changes, `Z_FULL_FLUSH` + `inflateSync()`, and dictionary negotiation via `Z_NEED_DICT`.
- Risks: this is a demo, not a hardened test harness; it uses K&R-style function definitions, process-wide `exit(1)`, fixed-size buffers, and weak assertions such as expecting exact `gzprintf()`/`gzputs()` counts; one local bug is visible in `test_sync()` where `inflate()` is called and then `CHECK_ERR(err, "inflate")` checks the preexisting `err` value instead of the return from that call.
- Study notes: useful as an API cookbook; pair each test with the corresponding library entry points in `deflate.c`/inflate code to see how public semantics map to internal states.

# Research: sources/binutils-gdb/sim/m68hc11/dv-nvram.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/dv-nvram.c`
- Purpose: generic persistent RAM device backed by a file, intended for battery-backed non-volatile memory.
- Important symbols/config: `struct nvram`, property `file`, property `mode` with `save-all`, `save-modified`, `map`, and the read/write hooks `nvram_io_read_buffer` / `nvram_io_write_buffer`.
- Dependencies: simulator hardware attachment API plus host file I/O (`open`, `read`, `write`, `lseek`).
- Integration role: a simple mapped memory device used by `interp.c` as default persistent RAM for 68HC11/68HC12 boards.
- Risks: `map` mode is declared but hard-aborts as unimplemented; there is no visible device teardown to close the persistent fd in `save-modified` mode; out-of-range accesses are silently clipped rather than faulted.
- Study notes: `save-all` rewrites the entire backing file on every write, while `save-modified` keeps the file open and patches byte ranges in place.

# Research: sources/bpf-next/lib/xz/xz_dec_test.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_dec_test.c`
- Purpose: character-device test harness for feeding `.xz` files into the in-kernel decoder and logging result status plus CRC32 of decompressed output.
- Important symbols: `DICT_MAX`, `DEVICE_NAME`, global decoder state `state`, `ret`, `buffers`, file ops `xz_dec_test_open()`, `xz_dec_test_release()`, `xz_dec_test_write()`, module init/exit.
- Dependencies/config: built only with `CONFIG_XZ_DEC_TEST`; depends on `linux/xz.h`, character-device APIs, userspace copy helpers, and generic CRC32.
- Integration role: developer/debug aid, not production decompression plumbing.
- Risks: single global decoder means only one open at a time. The interface treats extra data after first stream as garbage and logs it. Output is discarded except for CRC, so this is validation-only.
- Study notes: good executable example of the public streaming API and expected `xz_ret` handling.

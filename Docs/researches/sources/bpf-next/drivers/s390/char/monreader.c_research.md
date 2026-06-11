# Research: sources/bpf-next/drivers/s390/char/monreader.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/monreader.c`
- Purpose: misc character driver that connects to z/VM `*MONITOR` via IUCV and streams monitor records out of a DCSS segment.
- Important symbols/config: `MON_MSGLIM` fixed queue depth, `struct mon_msg`/`mon_private`, DCSS selection via module param `mondcss`, IUCV callbacks (`mon_iucv_*`), and file ops `mon_open/read/poll/release`.
- Dependencies/integration: requires `machine_is_vm()`, IUCV transport, external memory/DCSS helpers (`segment_type/load/unload`), and EBCDIC conversion for service connect data.
- Risks: single-open enforcement via `MON_IN_USE`; queue overflow turns into `-EOVERFLOW` on next read after reply bookkeeping; monitor record parsing trusts DCSS layout after `mon_check_mca()` bounds tests and reads through `__va()` of shared memory addresses.
- Study notes: reads first return the 12-byte monitor control element, then payload records; successful completion requires replying to each IUCV message with `iucv_message_reply()`.

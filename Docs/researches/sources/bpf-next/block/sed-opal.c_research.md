# Research: sources/bpf-next/block/sed-opal.c

Source group: `group-000967-46834d6c4eba`
Grouped report: `Docs/researches/groups/group-000967-46834d6c4eba_research.md`

## `sources/bpf-next/block/sed-opal.c`
Large TCG Opal SED implementation covering discovery, session establishment, command/response encoding, token parsing, keyring-backed secret retrieval, suspend/resume unlock caching, and `sed_ioctl()` dispatch for the userspace ABI. Key symbols are `struct opal_dev`, the static `opaluid`/`opalmethod` tables, `execute_steps()`, `response_parse()`, `cmd_start()`/`cmd_finalize()`, `init_opal_dev()`, `opal_unlock_from_suspend()`, and the many step arrays that model protocol transactions; dependencies include `uapi/linux/sed-opal.h`, `opal_proto.h`, keyring APIs, `copy_{to,from}_user`, and a transport callback `sec_send_recv`; risks are fixed buffer/token limits (`IO_BUFFER_LENGTH`, `MAX_TOKS`), extensive hand-rolled binary parsing/building, stateful reuse of `prev_data`/saved unlock keys, and protocol branches where controller-side session teardown is assumed; study the discovery path first, then the token codec, then one ioctl flow such as lock/unlock or revert.

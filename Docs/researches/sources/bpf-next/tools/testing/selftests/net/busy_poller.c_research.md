# Research: sources/bpf-next/tools/testing/selftests/net/busy_poller.c

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/busy_poller.c`
- Purpose: standalone selftest helper that configures per-NAPI settings through YNL, then runs a TCP listener using epoll busy-poll ioctls and writes received payloads to an output file.
- Important symbols: `cfg_*` globals hold CLI state; the local `epoll_params` fallback and `EPIOCSPARAMS`/`EPIOCGPARAMS` compat block hide libc header lag; `parse_opts()` validates integer ranges; `setup_queue()` fetches a NAPI id for `cfg_ifindex` and applies defer/GRO/IRQ/threaded settings; `run_poller()` creates the socket, programs epoll busy-poll params, accepts one connection, and drains reads into `write_chunk()`.
- Dependencies/integration: depends on generated YNL netdev bindings via `ynl.h` and `"netdev-user.h"`, kernel epoll busy-poll ioctl support, and a caller that passes an interface index plus output path. This is clearly meant to support higher-level net selftests rather than be a general tool.
- Risks/study notes: `setup_queue()` assumes the first returned NAPI object is the right one; `bind()` calls `error(0, ...)` and does not exit on failure; the output file is opened without `O_TRUNC`; the event loop treats any nonpositive `read()` as loop termination, so `EAGAIN` and EOF are not distinguished.

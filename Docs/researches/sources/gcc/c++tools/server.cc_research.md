# Research: sources/gcc/c++tools/server.cc

## Purpose
`server.cc` implements the standalone GCC C++ modules mapper server. It parses CLI options, configures `module_resolver`, opens either stdio or socket-based Cody transports, and multiplexes client requests until shutdown.

## Important APIs/data structures
Major globals are `flag_noisy`, `flag_one`, `flag_sequential`, `flag_map`, `flag_xlate`, and `flag_root`. Networking support uses `netmask`, `netmask_cmp`, `netmask_set_t`, and `accept_addrs` for allowlists. Important functions are `process_args`, `accept_from`, `process_server`, `close_server`, `open_server`, `server`, `maybe_parse_socket`, and `main`. It also relies heavily on `Cody::Server` state transitions between `READING` and `WRITING`.

## Control flow
`main` installs signal handlers, parses options, instantiates `module_resolver`, optionally loads tuple files, sets the repository root, and chooses stdio or listening-socket mode. In stdio mode it runs a simple read/process/write loop. In socket mode `server()` accepts connections, tracks them in a stable vector, and uses `epoll`, `pselect`, or `select` to wait for readable or writable endpoints. `process_server()` performs nonblocking reads or writes, triggers `ProcessRequests()`, then flips readiness direction. Signals either request graceful termination or immediate socket shutdown.

## Dependencies
This file depends on `config.h`, `resolver.h`, `version.h`, `ansidecl.h`, `libiberty.h`, POSIX file APIs, signals, and optional networking APIs such as Unix sockets, IPv6 sockets, `epoll`, `select`, and `getopt_long`.

## Integration points
The main integration is `Cody::Server`, which supplies the protocol engine, and `module_resolver`, which supplies the semantic answers. It also integrates with filesystem tuple files, local or IPv6 listening sockets, and GCC/libiberty error/version facilities.

## Risks
The file has several portability branches, so platform coverage is a risk: nonblocking behavior, `accept4`, `epoll`, signal wakeups, and IPv6 masking all vary by host. Connection lifecycle bugs could leak descriptors or stall readiness changes. Misparsed socket specs or tuple-file errors degrade startup behavior.

## Test/build signals
Build signals are the many `HAVE_*` feature macros and successful linking against socket/libiberty support. Useful runtime signals include CLI `--help`/`--version`, noisy logging, tuple-file load failures, mapper request handling over stdio, and connection acceptance/rejection tests for allowed source masks.

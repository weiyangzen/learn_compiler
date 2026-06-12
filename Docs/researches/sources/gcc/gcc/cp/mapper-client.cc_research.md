# Research: sources/gcc/gcc/cp/mapper-client.cc

## Purpose
`mapper-client.cc` implements the C++ modules mapper connection layer. It interprets the mapper option string, opens a mapper through files, pipes, sockets, or an in-process resolver, performs the initial Cody protocol handshake, records dependency edges for tuple files, and tears the connection down while reporting mapper failures.

## Important APIs and Data Structures
- `module_client`: concrete wrapper over `Cody::Client` with extra process and signal bookkeeping.
- `spawn_mapper_program()`: helper that parses a `|program args` mapper spec, optionally resolves `@program` relative to GCC's install directory, launches the subprocess with `pex`, and returns a `module_client` connected over pipes.
- `module_client::open_module_client(...)`: main entry point. It parses the mapper option syntax and constructs either direct-FD, local-socket, inet-socket, subprocess, tuple-file, or default in-process resolver backends.
- `module_client::close_module_client(...)`: shutdown path for both direct and indirect clients, including process-status checks and SIGPIPE restoration.
- `module_resolver`: resolver implementation used for in-process handling of tuple files or default `gcm.cache`.
- `Cody::Client`, `Cody::Server`, and packet codes such as `PC_CONNECT`, `PC_ERROR`, `PC_PATHNAME`: protocol layer used for handshake and repo discovery.

## Control Flow
- `open_module_client()` begins by parsing the mapper option `o`. It splits any trailing `?ident` suffix, then dispatches on the first character of the remaining spec.
- `<...>` specs open explicit FDs or named pipes for read/write channels, with `<>` meaning stdin/stdout.
- `=` specs open a local socket via `Cody::OpenLocal()` when networking support is enabled.
- `|` specs route to `spawn_mapper_program()`, which tokenizes the command, launches it with `pex_run()`, and wires up pipe endpoints for the Cody client.
- Other non-empty specs are treated as either tuple-file paths or `host:port` addresses; successful `host:port` parsing attempts `Cody::OpenInet6()`, otherwise the code falls back to an in-process `module_resolver`.
- The in-process fallback constructs `module_resolver`, optionally opens and reads the tuple file, adds it to `mkdeps` dependency tracking, or sets the default module repo to `gcm.cache`.
- After transport creation, non-direct clients temporarily ignore `SIGPIPE`, then the code performs a two-packet Cody handshake: `Connect("GCC", ident)` and `ModuleRepo()`, unpacked through `Cork()/Uncork()`.
- The returned packets populate `module_client::flags` from `PC_CONNECT` and invoke the supplied `set_repo` callback if the repo reply is a pathname.
- `close_module_client()` distinguishes direct in-process clients from subprocess/FD-based clients. It deletes in-process server/resolver objects directly, or closes descriptors, waits for the subprocess via `pex_get_status()`, reports signals/non-zero exit, restores `SIGPIPE`, and finally deletes the client wrapper.

## Dependencies
- GCC/common runtime: `system.h`, `libiberty.h`, `mkdeps.h`, `diagnostic-core.h`, `intl.h`, `line-map.h`, `rich-location.h`.
- Modules protocol/resolver stack: `mapper-client.h`, `../../c++tools/resolver.h`, `module_resolver`, `Cody::Client`, `Cody::Server`.
- Process and FD handling: `pex_*`, `open`, `close`, `dup`, `fileno`, `signal`, `strsignal`, `WIFSIGNALED`, `WEXITSTATUS`.
- Optional networking helpers guarded by `CODY_NETWORKING`.

## Integration Points
- The C++ modules front end uses `open_module_client()` to obtain a mapper transport before resolving module names to compiled module interface files.
- Tuple-file mode integrates with dependency generation through `deps_add_dep()`, so mapper files participate in rebuild decisions.
- The `set_repo` callback feeds the resolved module repository path back into higher-level front-end state.
- The file is paired directly with `mapper-client.h`, which exposes the public class shape to the rest of the front end.

## Risks
- The option-string parser multiplexes several transport syntaxes into one entry point; malformed strings can take surprising fallback paths, especially between tuple-file and `host:port` handling.
- Networked modes are compile-time optional. Behavior differs materially when `CODY_NETWORKING` is disabled, producing `"disabled"` diagnostics instead of attempting connections.
- SIGPIPE handling is process-global while the client is active; mistakes here could affect unrelated I/O behavior in the compiler process.
- Subprocess launch uses shell-like argv splitting via `buildargv()`. Quoting and platform portability semantics are inherited from libiberty rather than the user's shell.
- Handshake success assumes exactly ordered Cody packets for connect and repo discovery; protocol drift between client and resolver would surface as runtime diagnostics.

## Test/Build Signals
- No standalone tests are declared in the file.
- Build-time behavior depends on `CODY_NETWORKING`, `HOST_HAS_O_CLOEXEC`, and platform socket/PEX support.
- High-signal runtime failures include `error_at()` diagnostics for transport open/read/handshake failures and subprocess exit/signal reporting in `close_module_client()`.
- Tuple-file parsing success is indirectly signaled by dependency registration and absence of `"reading"` errors during `read_tuple_file()`.

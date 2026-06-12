# Research: sources/distcc/src/zeroconf.c

## Purpose
Implements distcc Zeroconf host discovery. It spawns or reuses a background daemon that browses Avahi `_distcc._tcp` services, resolves host metadata, writes a transient hosts file under the user's distcc state directory, and feeds that file back into normal distcc host parsing.

## Important APIs/Data Structures
- `struct daemon_data` holds daemon-global state: linked `hosts`, host-file fd, slot count, and Avahi client/browser/poll objects.
- `struct host` models one discovered service, including Avahi interface/protocol IDs, service/domain names, resolved address/port, CPU/job counts, and a pending resolver handle.
- `generic_lock()` abstracts file locking across `fcntl`, `flock`, or `lockf`.
- `write_hosts()` serializes resolved hosts as `host:port/jobs` lines and suppresses duplicate services.
- `resolve_reply()`, `browse_reply()`, and `client_callback()` are the Avahi event callbacks.
- `daemon_proc()` is the daemon main loop.
- `dcc_zeroconf_add_hosts()` is the client-facing entry point that ensures the daemon exists, reads the generated host file, and calls `dcc_parse_hosts()`.

## Control Flow
- `dcc_zeroconf_add_hosts()` computes `zeroconf/lock` and `zeroconf/hosts` paths, probes the lock file, and forks a daemon if none is active.
- The child daemon closes inherited fds, detaches, enters `daemon_proc()`, creates Avahi objects, derives a DNS-SD subtype from compiler version/machine, and starts browsing.
- `browse_reply()` allocates `struct host` entries for newly seen services and creates per-service resolvers.
- `resolve_reply()` extracts `cpus` and `jobs` TXT records, stores address/port, drops the resolver, and rewrites the hosts file.
- The daemon exits after `MAX_IDLE_TIME` seconds without host-file reads, using access time as the liveness signal.
- The client side reads the hosts file under a read lock and hands its text to the ordinary host parser.

## Dependencies
- External libraries: Avahi client/common/simple-poll APIs and POSIX file/process APIs.
- Distcc-local dependencies: `dcc_get_subdir()`, `dcc_parse_hosts()`, `dcc_readx()`, `dcc_writex()`, logging helpers, and exit-code infrastructure from included distcc headers.
- Service subtype generation depends on `dcc_get_gcc_version()`, `dcc_get_gcc_machine()`, and `dcc_make_dnssd_subtype()` from the paired header/API surface.

## Integration Points
- Populates the same `dcc_hostdef` list format used by normal host-spec parsing, so Zeroconf augments rather than replaces existing host handling.
- Uses a filesystem contract in the user's distcc directory: `lock` coordinates daemon ownership and `hosts` is the discovered-host cache.
- DNS-SD browsing is filtered by compiler version/machine subtype, which ties discovery to compatible compiler fleets.

## Risks
- Idle detection relies on file `atime`; mounts with `noatime` or relaxed timestamp behavior can keep the daemon alive too long or terminate it too early.
- Duplicate suppression is service-name based, so heterogeneous records reusing a name are collapsed.
- Resolver failure paths free the host entry directly; correctness depends on Avahi callback lifetimes not reusing freed state.
- The daemon forks and closes all fds aggressively; any future embedding assumption about inherited descriptors would break.

## Test/Build Signals
- The file is part of the distcc source tree and exports the `dcc_zeroconf_add_hosts()` path used by host resolution.
- The listed Python tests do not target this file directly, so validation appears indirect through broader distcc integration coverage rather than a dedicated Zeroconf harness in the provided subset.

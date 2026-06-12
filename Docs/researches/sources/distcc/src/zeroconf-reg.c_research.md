# Research: sources/distcc/src/zeroconf-reg.c

## Purpose
Registers and unregisters a distcc service over DNS-SD/mDNS using Avahi so clients can discover available distccd instances automatically.

## Important APIs/data structures
- `struct context` holds the service name, Avahi threaded poll, client, entry group, port, CPU count, and job limit.
- `dcc_zeroconf_register()` allocates the context, creates the Avahi client/poll objects, and starts the background event loop.
- `dcc_zeroconf_unregister()` tears everything down.
- Internal callbacks `publish_reply()` and `client_callback()` handle Avahi state changes.

## Control flow
Registration builds a default service name of `distcc@<hostname>`, starts an `AvahiThreadedPoll`, and lets `client_callback()` invoke `register_stuff()` when the client reaches `AVAHI_CLIENT_S_RUNNING`. `register_stuff()` creates an entry group if needed, assembles TXT records including CPU/job counts and compiler metadata, publishes the main service plus an optional subtype, and commits the entry group. On name collisions, `publish_reply()` asks Avahi for an alternative service name and retries registration. Disconnections trigger Avahi client recreation.

## Dependencies
Depends on Avahi client/publish/thread-watch APIs and on distcc helpers that derive compiler version, GNU host, and DNS-SD subtype strings.

## Integration points
This module is optional service-discovery infrastructure for the daemon. It advertises runtime capacity metadata that discovery clients can use when selecting servers.

## Risks
The code assumes Avahi availability and uses a separate threaded poll, which introduces lifecycle complexity absent from the rest of the largely process/fork-based codebase. Registration failure handling is mostly “log and quit the poll”. Service metadata correctness depends on external compiler-info helpers.

## Test/build signals
Build requires Avahi development headers/libs. Runtime signals are visible `_distcc._tcp` advertisements, stable collision handling, and clean unregister behavior without leaked background threads.

# Research: sources/distcc/src/where.h

## Purpose
Declares the host-selection and local-slot-locking APIs used by distcc scheduling code.

## Important APIs/data structures
- `dcc_read_localslots_configuration()`
- `dcc_pick_host_from_list_and_lock_it()`
- `dcc_lock_local()`
- `dcc_lock_local_cpp()`

## Control flow
There is no logic in the header. It exposes blocking lock-acquisition operations implemented in `where.c`.

## Dependencies
Requires `struct dcc_hostdef` visibility at include sites.

## Integration points
Included by client-side scheduling and execution code that needs a build host or a local CPU slot.

## Risks
The interface is intentionally small but returns live lock fds and host pointers, so callers must manage lock release and host ownership consistently with the wider scheduler.

## Test/build signals
Compile success and correct linkage to `where.c` are the direct signals. Runtime validation comes from host-selection behavior.

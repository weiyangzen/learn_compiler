# Research: sources/distcc/src/include_server_if.h

## Purpose
- Declares the public interface between distcc and the include-server feature.

## Important APIs/Data Structures
- Exports `dcc_talk_to_include_server`, `dcc_get_original_fname`, and `dcc_approximate_includes`.
- No structs are defined here, but `dcc_approximate_includes` takes a `struct dcc_hostdef *`, linking the interface to host capability selection.

## Control Flow
- Header only. The intended flow is connect/talk to the include server, decode original filenames, then approximate and print include relationships.

## Dependencies
- Assumes `struct dcc_hostdef` is visible before inclusion.
- Implementation is in `include_server_if.c`.

## Integration Points
- Used by client-side code that activates include-server or pump-style preprocessing acceleration.

## Risks
- Sparse declarations leave behavior, ownership, and output format implicit.
- Include ordering is important because the header forward-references `struct dcc_hostdef` without declaring it locally.

## Test/Build Signals
- Small API surface with three symbols.
- Main build signal is successful linking against the socket/RPC-heavy implementation.

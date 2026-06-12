# Research: sources/gcc/libcody/packet.cc

## Purpose
`sources/gcc/libcody/packet.cc` implements the manual lifetime-management pieces of libcody’s `Packet` type. It destroys the currently active payload variant and move-constructs a new payload from another packet.

## Important APIs/Data Structures
- `Cody::Packet` is a tagged union-style container whose active member is selected by `cat`.
- `Packet::Destroy()` dispatches on `cat` and explicitly invokes the destructor for non-trivial union members.
- `Packet::Create(Packet &&)` copies the packet metadata fields `cat`, `code`, and `request`, then constructs the active payload in place.
- The non-trivial payload members visible here are `std::string` for `STRING` packets and `std::vector<std::string>` for `VECTOR` packets; all other categories use the `integer` storage path.

## Control Flow
- `Destroy()` uses a `switch` on `cat`. For `STRING`, it aliases `std::string` to a local `S` type and calls the destructor explicitly; for `VECTOR`, it does the same with `std::vector<std::string>`; other categories require no action.
- `Create(Packet &&t)` first copies the packet tag and bookkeeping fields from the source packet.
- It then switches on the category: string and vector payloads are move-constructed in place with placement `new`, while scalar categories copy the source `integer`.
- The implementation assumes callers have already arranged object lifetime correctly, for example by destroying the old active member before constructing a new one.

## Dependencies
- Includes `internal.hh`, which transitively provides the `Packet` declaration and standard-library types used in the union.
- Uses placement `new`, explicit destructor calls, `std::move`, `std::string`, and `std::vector<std::string>`.

## Integration Points
- This is a low-level support file for the protocol/message subsystem; packet parsing or serialization code elsewhere depends on correct variant lifetime handling here.
- Any move constructor, move assignment operator, parser, or message buffer code built around `Packet` likely delegates to these helpers.
- Correct behavior here is prerequisite for the server/request path because malformed packet lifetime management would corrupt protocol state.

## Risks
- This style of tagged-union management is easy to misuse; if callers invoke `Create` without first destroying the active member, leaks or double-destruction become possible.
- The default branch assumes all non-string/non-vector categories are safely represented by `integer`; adding a new non-trivial variant without updating this file would be a latent bug.
- Explicit destructor invocation and placement `new` bypass safer RAII patterns, so maintenance changes require care around exception safety and moved-from states.

## Test/Build Signals
- Unit tests should cover moves and destruction across all packet categories, especially repeated reassignment between scalar, string, and vector states.
- AddressSanitizer/UBSan runs are particularly valuable because the main failure modes are lifetime and union misuse rather than algorithmic errors.
- Compile success confirms declaration/definition agreement for `Packet`, but runtime memory tooling is the more meaningful signal for this file.

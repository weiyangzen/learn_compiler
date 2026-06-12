# Research: sources/cmake/Utilities/cmcurl/lib/altsvc.h

## Purpose
This header defines the internal Alt-Svc cache types and exported functions used by curl's HTTP stack to manage alternative service mappings.

## Important APIs/Data Structures
- `MAX_ALTSVC_ENTRIES` sets the maximum cache size to 5000 entries.
- `struct althost` stores `host`, `port`, and `alpnid`.
- `struct altsvc` stores source and destination hosts, expiry time, list node linkage, and a `persist` bit.
- `struct altsvcinfo` stores the backing filename, linked-list head, and public flag bitmask.
- Exported functions include cache lifecycle, persistence, parsing, control, and lookup entry points.

## Control Flow
There is no executable logic here. The header defines the contract that `altsvc.c` implements. When Alt-Svc support is disabled, `Curl_altsvc_save` and `Curl_altsvc_cleanup` collapse to no-op macros, which lets callers compile without feature-specific ifdefs.

## Dependencies
- Includes `curl_setup.h` and, in the enabled case, `llist.h`.
- Depends on externally defined `enum alpnid`, `struct Curl_easy`, and curl core types such as `CURLcode`.

## Integration Points
- Used by HTTP code that receives `Alt-Svc:` headers and by connection logic that wants alternative destinations.
- The `flags` field in `struct altsvcinfo` is the handoff point from public option handling to lookup behavior.
- The list-node member embeds each entry directly in curl's generic linked-list infrastructure.

## Risks
- Exposing struct layout to multiple internal users means any field reordering has ABI-like consequences inside the vendored curl subtree.
- Disabled-feature macros only stub a subset of functions, so callers still need to respect the broader feature contract.

## Test/Build Signals
- Compile guards make support presence explicit.
- The separate `lookup` API that returns both a destination entry and `psame_destination` shows the design expects nuanced connection reuse decisions, not just a boolean cache hit.

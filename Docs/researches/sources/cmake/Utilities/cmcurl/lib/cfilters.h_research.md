# Research: sources/cmake/Utilities/cmcurl/lib/cfilters.h

## Purpose
Defines the core connection-filter abstraction used throughout cmcurl: filter type callbacks, filter instance layout, control/query IDs, type flags, chain-management APIs, connection orchestration APIs, and helper macros for nested easy-handle tracking.

## Important APIs/Data Structures
- Callback typedefs such as `Curl_cft_connect`, `Curl_cft_send`, `Curl_cft_recv`, `Curl_cft_shutdown`, `Curl_cft_query`, and `Curl_cft_cntrl`.
- `struct Curl_cftype` describes a filter implementation with behavior hooks, type flags, and logging metadata.
- `struct Curl_cfilter` is the runtime chain node containing its type, next pointer, context, owning connection, socket index, and `connected` / `shutdown` bits.
- Query constants `CF_QUERY_*` and control constants `CF_CTRL_*` define the protocol through which filters communicate capabilities and state.
- Type flags such as `CF_TYPE_IP_CONNECT`, `CF_TYPE_SSL`, `CF_TYPE_MULTIPLEX`, `CF_TYPE_PROXY`, `CF_TYPE_HTTP`, `CF_TYPE_SETUP`, and `CF_TYPE_HTTPSRR` are central to chain introspection.
- `struct cf_call_data` and `CF_DATA_SAVE` / `CF_DATA_RESTORE` / `CF_DATA_CURRENT` macros manage nested filter invocation context.

## Control Flow
- The header does not execute logic, but it defines the runtime calling conventions every filter follows.
- Control flow through the framework is top-down for control events and normal connect/send/recv operations, while many query paths are delegated downward until answered.
- The header explicitly documents that some callbacks must not chain to `cf->next` themselves because the framework owns that traversal policy.
- Pollset adjustment is documented as an ordered override mechanism where lower filters can refine upper-filter readiness decisions.

## Dependencies
- Includes `curlx/timediff.h` and forward-declares related types such as `Curl_easy`, `connectdata`, `Curl_dns_entry`, `bufq`, and `curl_tlssessioninfo`.
- Serves as the contract shared by socket, TLS, proxy, HTTP, and setup-filter implementations.

## Integration Points
- Used directly by all concrete cfilter implementations and by the generic runtime in `cfilters.c`.
- Encodes the interface boundaries that `connect.c`, `conncache.c`, and transport/protocol filters rely on for cross-layer coordination.
- The query/control identifiers are integration glue between otherwise independent filter types.

## Risks
- The framework is convention-heavy: misuse of a callback’s chaining rules or control/query semantics can produce subtle bugs that still compile cleanly.
- Raw integer query and control IDs are efficient but not type-safe.
- Type flags drive important logic such as SSL detection and setup-filter removal; incorrect flagging in a filter type would misclassify the chain.

## Test/Build Signals
- The macros contain extra depth assertions in debug builds, which help catch missing `CF_DATA_RESTORE` or nested-call misuse.
- This header is foundational enough that broad compilation across all filter users is itself a strong signal.
- Effective runtime tests should validate query/control propagation and type-flag-based behavior, not just individual callback compilation.

# Research: sources/cmake/Utilities/cmcurl/lib/hash.h

## Purpose
Declares curl’s generic hash table abstraction, including function-pointer contracts for hashing, key comparison, payload destruction, and iteration.

## Important APIs/Data Structures
- Function-pointer types:
  - `hash_function`
  - `comp_function`
  - `Curl_hash_dtor`
  - `Curl_hash_elem_dtor`
- `struct Curl_hash_element`
  - next pointer
  - payload pointer
  - optional element-specific destructor
  - key length and inline key storage
- `struct Curl_hash`
  - bucket table
  - hash/comparison/destructor callbacks
  - slot count and element count
  - debug init marker
- `struct Curl_hash_iterator`
  - target hash
  - current slot index
  - current element
  - debug init marker
- API surface:
  - init/add/add2/delete/pick/destroy/count/clean/clean_with_criterium
  - `Curl_hash_str`
  - `curlx_str_key_compare`
  - iterator start/next
  - optional debug printer

## Control Flow
- The header defines a container contract rather than execution logic.
- It supports two destructor modes:
  - one default destructor for the entire hash
  - optional per-element destructor overriding the default
- Iteration is explicit and stateful through `Curl_hash_iterator`.

## Dependencies
- `curl_setup.h`
- standard size types and curl memory/debug infrastructure brought in downstream

## Integration Points
- Any internal module needing a small hash map can instantiate `Curl_hash` with appropriate hash and comparator functions.
- `Curl_hash_str` and `curlx_str_key_compare` provide a ready-made string-key configuration.

## Risks
- The inline `char key[1]` flexible-storage idiom depends on correct paired allocation logic in `hash.c`.
- Callers must provide non-null destructor/hash/comparator functions and obey key-length semantics consistently.

## Test/Build Signals
- Build signal is API consistency with `hash.c`.
- Runtime confidence comes from the unit tests referenced by the implementation and from consumers exercising cleanup semantics correctly.

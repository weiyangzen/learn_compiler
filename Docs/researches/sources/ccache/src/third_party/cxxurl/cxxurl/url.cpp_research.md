# Research: sources/ccache/src/third_party/cxxurl/cxxurl/url.cpp

## Purpose
This translation unit implements a mutable URL parser/builder. It validates, normalizes, decodes, and re-encodes URL components, with special handling for schemes, authorities, IPv4/IPv6 hosts, query pairs, and fragments.

## Important APIs/Data Structures
- Character classification helpers in the anonymous namespace drive validation:
  - `tbl[256]`
  - `is_char`, `is_chars`, `is_scheme`, `is_ipv4`, `is_valid_ipv4`, `is_ipv6`, `is_valid_ipv6`, `is_port`
- Normalization helpers:
  - `normalize_scheme`
  - `normalize_reg_name`
  - `normalize_IPv6`
  - `normalize_path`
- Decoding/encoding helpers:
  - `decode`
  - `decode_plus`
  - stream wrappers `encode`, `encode_query_key`, `encode_query_val`
- `Url` member implementations:
  - state mutation: `scheme`, `user_info`, `host`, `port`, `path`, `fragment`, `clear`
  - lifecycle/state sync: `assign`, `parse_url`, `build_url`, `output`
- Query data is stored as `Url::Query`, populated in `parse_url` via `emplace_back(key, val)`.

## Control Flow
- Parsing is lazy. Public getters and some setters force `lazy_parse()`, which calls `parse_url()` only when `m_parse` is false.
- `parse_url()` performs a staged parse:
  1. Rejects oversized input.
  2. Scans for scheme delimiters and structural separators.
  3. Parses authority when `//` is present, including optional user info, host literal, and port.
  4. Validates path characters.
  5. Splits query on `=`, `;`, and `&`, percent-decodes keys/values, and appends them to the query vector.
  6. Decodes and stores fragment text.
  7. Normalizes scheme/host/path before committing fields back into the `Url` object.
- `build_url()` performs the reverse:
  1. Forces parsing first.
  2. Emits scheme, authority, path, query, and fragment in order.
  3. Applies component-specific escaping rules.
  4. Rejects invalid state combinations such as user info without host or host-relative path violations.
- Host handling branches on literal type:
  - IPv4 is validated numerically.
  - IPv6 is validated and normalized to compressed lowercase form.
  - Registered names are lowercased.
  - Bracketed non-IPv6 literals are treated as IPvFuture-style data using `ip_v`.

## Dependencies
- Includes the local interface header `url.hpp`.
- Uses only standard library facilities visible in this file: algorithms, streams, strings, vectors, iterators, integer types, and exceptions propagated through `Url::parse_error`/`Url::build_error`.
- No project-local code outside `url.hpp` is referenced.

## Integration Points
- Implements the methods declared by `Url` in `url.hpp`; this file is the behavioral core behind the public URL API.
- Build integration is via the `dep_cxxurl` static library defined in the adjacent CMake file.
- Query serialization format is coupled to `Url::KeyVal::key()`/`val()` semantics from the header.
- Consumers rely on normalization side effects, for example:
  - scheme lowercasing
  - default-port elision for `http:80` and `https:443`
  - path dot-segment cleanup
  - IPv6 canonical compression

## Risks
- URL correctness is hand-rolled rather than delegated to a well-tested parser, so RFC edge cases may be missed.
- `normalize_path()` collapses dot segments and may change relative paths in ways callers do not expect.
- Query parsing accepts both `&` and `;` separators and stores empty values, which may not match every caller’s encoding contract.
- `host()` overload semantics are subtle: `ip_v` both constrains parsing and encodes IPvFuture-style literals.
- `build_url()` sets `m_built=false` immediately before assigning `m_url`; that means the “built” flag does not reflect the freshly materialized string in the obvious way and could be surprising during maintenance.
- Size limits are enforced in multiple component setters (`host`, `path`, `fragment`, overall URI), so callers can fail at mutation time as well as parse time.

## Test/Build Signals
- The file throws detailed `parse_error` and `build_error` messages, which suggests expected negative-path testing around malformed URLs.
- There are explicit branches for IPv4, IPv6, IPvFuture-style literals, relative paths, query decoding, and fragment decoding; these are the main behavioral surfaces worth covering.
- No in-file tests or assertions exist; validation confidence depends on external tests.
- Since this is the only compiled source for `dep_cxxurl`, any ABI or behavior regression in URL handling lands here.

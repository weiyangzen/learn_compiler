# Research: sources/bpf-next/tools/net/ynl/lib/ynl.h

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

## `sources/bpf-next/tools/net/ynl/lib/ynl.h`
- Purpose: public C API surface for the YNL runtime.
- Important symbols:
  - `enum ynl_error_code` defines library-specific failures beyond plain `errno`.
  - `struct ynl_error` is the main error-reporting object exposed through `struct ynl_sock.err`.
  - `struct ynl_family` is generated metadata used to instantiate a socket.
  - `struct ynl_sock` is the opaque-ish runtime state container; only `err` is meant for normal consumers.
  - Convenience APIs: `ynl_sock_create()`, `ynl_sock_destroy()`, `ynl_subscribe()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`, `ynl_ntf_free()`, `ynl_socket_get_fd()`.
  - Dump helpers: `ynl_dump_foreach`, `ynl_dump_empty()`, `ynl_has_ntf()`.
- Dependencies: includes kernel genetlink/types headers and private runtime definitions from `ynl-priv.h`.
- Integration role: generated family headers/code will expose typed request/reply wrappers on top of these generic structs and functions.
- Risks:
  - `struct ynl_sock` exposes many internals in the header; callers can technically depend on non-public fields despite comments warning otherwise.
  - `ynl_dump_empty()` depends on the sentinel `YNL_LIST_END`, which is defined elsewhere; misuse of raw dump pointers would be easy.
- Study notes: the API intentionally keeps notification and dump traversal minimal and C-friendly rather than object-oriented; most type richness is expected to come from codegen.

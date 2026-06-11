# Research: sources/bpf-next/include/trace/events/afs.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/afs.h`
- Purpose: extensive AFS/YFS tracepoint suite for RPC lifecycle, directory edits, callback handling, server/cell/volume refs, probe rotation, file locking, and protocol errors.
- Important symbols/configuration: a large number of enums and symbolic maps are declared in macro lists, then exported with `TRACE_DEFINE_ENUM`. Tracepoints span call receive/send/state, FS/VL call creation helpers, directory validation/editing, callback/vnode invalidation, I/O and protocol errors, flock operations/events, server/volume/cell/alist/estate refs, FS/VL probes, and server rotation.
- Dependencies/integration: depends on `linux/tracepoint.h` plus many AFS/RxRPC domain structs referenced in prototypes and `TP_fast_assign` blocks. This header is primarily observability surface for AFS internals rather than an API boundary.
- Integration role: the tracepoints encode rich domain identifiers such as `debug_id`, `afs_fid`, `sockaddr_rxrpc`, and operation IDs, often with symbolic rendering split between AFS and YFS op spaces.
- Risks/study notes: very dense macro content; compile errors are likely if any referenced enum or struct field changes. String copies are often truncated to 23 chars into fixed arrays. Because many traces access nested live state (`op->fetch.subreq`, `call->peer`, etc.), lifetime assumptions in call sites matter.

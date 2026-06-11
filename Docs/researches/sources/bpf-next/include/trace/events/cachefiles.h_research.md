# Research: sources/bpf-next/include/trace/events/cachefiles.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/cachefiles.h`
- Purpose: tracepoint catalog for CacheFiles object lifecycle, lookup/create/remove operations, coherency checks, read preparation, I/O, truncation, error paths, and on-demand cache protocol messages.
- Important symbols/configuration: multiple local enums (`cachefiles_obj_ref_trace`, `fscache_why_object_killed`, `cachefiles_coherency_trace`, `cachefiles_trunc_trace`, `cachefiles_prepare_read_trace`, `cachefiles_error_trace`) are defined once and exported with `TRACE_DEFINE_ENUM`; mapping macros like `cachefiles_obj_ref_traces` and `cachefiles_error_traces` provide readable output.
- Dependencies: includes only `linux/tracepoint.h`, but trace bodies depend on CacheFiles/FSCACHE types and helpers such as `struct cachefiles_object`, `struct cachefiles_msg`, `enum netfs_io_source`, `netfs_sreq_sources`, dentry/inode helpers, and endian conversion for inline aux data.
- Integration role: exposes CacheFiles state transitions and failures in a format suitable for correlating cache object IDs, backing inode numbers, and userland on-demand operations.
- Risks: many events dereference nested members (`obj->cookie->inline_aux`, `volume->vcookie`, `msg/load` structs) and assume valid call-site discipline. Object pointers may be nullable in some events and are explicitly guarded; readers should not assume all IDs are present.
- Study notes: the file is organized by trace domain: refcounting, VFS object operations, coherency, read path, error reporting, then on-demand protocol. The short symbolic strings are intentionally compact for live trace readability.

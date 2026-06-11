# Research: sources/bpf-next/security/tomoyo/gc.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/gc.c`
- Purpose: reclaims deleted policy objects, shared strings/conditions/groups, dead domains, and detached `tomoyo_io_buffer` instances with SRCU- and IO-buffer-awareness.
- Important symbols/config: `tomoyo_io_buffer_list` plus its spinlock, deletion helpers (`tomoyo_del_*`), reachability checks (`tomoyo_struct_used_by_io_buffer()`, `tomoyo_name_used_by_io_buffer()`), collector passes (`tomoyo_collect_entry()`), and async worker `tomoyo_gc_thread()`.
- Dependencies: all major runtime structures from `common.h`, memory accounting from `memory.c`, policy lists/domains/namespaces defined elsewhere, and `tomoyo_notify_gc()` calls from control-file open/close paths.
- Integration role: TOMOYO uses logical deletion (`is_deleted`) first; this file performs the deferred physical free once SRCU readers, IO buffers, and domain users no longer reference objects.
- Risks: GC correctness depends on subtle sequencing: unlink from list, drop lock, `synchronize_srcu()`, then extra checks for IO buffers and domain user counts; `tomoyo_struct_used_by_io_buffer()` dereferences `head->w.domain` without explicit NULL guard, relying on control-flow/state invariants.
- Study notes: pair this file with `memory.c`, `common.c` read/write state, and `condition.c` layout walking. The subsystem’s lifetime model is clearer after reading `tomoyo_try_to_gc()`.

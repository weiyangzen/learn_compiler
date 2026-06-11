# Research: sources/binutils-gdb/gdb/target.h

Source group: `group-000366-61aa37a4be86`
Grouped report: `Docs/researches/groups/group-000366-61aa37a4be86_research.md`

## `sources/binutils-gdb/gdb/target.h`
- Purpose: master public interface for GDB target backends. It defines target strata, transfer object types, wait/resume-facing APIs, the `target_ops` virtual interface, target stack/reference management, and the free-function wrappers the rest of GDB uses.
- Important symbols/configuration:
  - Core enums: `strata`, `thread_control_capabilities`, `target_object`, `target_xfer_status`.
  - Data structures: `target_info`, `memory_read_result`, `memory_write_request`, `target_stack`, `target_ops_ref_policy`.
  - Backend contract: `struct target_ops`, with a large set of virtual methods and `TARGET_DEFAULT_*` annotations used by code generation.
  - Helper abstractions: `target_ops_ref`, `process_target_ops_ref`, `target_ops_up`, `target_unpush_up`, `memory_breakpoint_target`.
  - Global policy vars exported to clients: `trust_readonly`, `may_write_*`, `may_insert_*`, `may_stop`, `target_async_permitted`, `target_non_stop_enabled`.
- Dependencies: includes many subsystem headers: `infrun`, `breakpoint`, `target-section`, `target/target.h`, `target/resume.h`, `target/wait*.h`, `memattr`, `btrace`, `record`, `tracepoint`, `fileio`, x86 xstate, displaced stepping helpers, etc.
- Integration role: this is the contract every target backend implements and every core subsystem consumes. It also exposes the wrapper APIs that normalize stack traversal and higher-level semantics.
- Risks:
  - `target_ops` is broad; adding methods affects generator output and many backends.
  - Comments document important semantic contracts not enforced by types, especially for `xfer_partial`, `wait`, `resume`, and fork/exec handling.
  - The `TARGET_DEFAULT_*` macros are parsed by scripts, so signature/comment/macro changes can break code generation.
- Study notes:
  - This header is the best entry point for understanding GDB target architecture.
  - Pay attention to which methods delegate by default and which are “must implement in some situations”.
  - `xfer_partial` semantics are especially important: successful/unavailable calls must set `*xfered_len > 0`.

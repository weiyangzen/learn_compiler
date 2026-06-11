## `sources/binutils-gdb/gdb/target.c`
- Purpose: central implementation of GDB’s target layer dispatch. It manages target stacks/strata, target command registration, memory/register/file I/O wrappers, process control, terminal ownership, permissions, tracing, and default behaviors for `target_ops`.
- Important symbols/configuration:
  - Global controls: `trust_readonly`, `may_write_registers`, `may_write_memory`, `may_insert_breakpoints`, `may_insert_tracepoints`, `may_insert_fast_tracepoints`, `may_stop`, `target_async_permitted`, `target_non_stop_enabled`, `auto_connect_native_target`.
  - Dispatch helpers: many `target_*` free functions delegate to `current_inferior ()->top_target ()`.
  - Stack/state: `target_stack::push/unpush/find_beneath`, `target_ops_ref_policy::decref`, `the_dummy_target`, `the_debug_target`, `the_native_target`.
  - Memory path: `memory_xfer_check_region`, `raw_memory_xfer_partial`, `memory_xfer_partial[_1]`, `target_xfer_partial`, `target_read`, `target_write`, `read_memory_robust`, `simple_verify_memory`.
  - File I/O virtualization: `fileio_fh_t`, `fileio_fhandles`, `target_fileio_*`, `fileio_handles_invalidate_target`.
  - Terminal control: `target_terminal::*`, `target_terminal_is_ours_kind`.
  - CLI/init: `add_target`, `add_deprecated_target_alias`, `INIT_GDB_FILE (target)`.
- Dependencies: tightly coupled to inferior/process/thread state, breakpoint insertion/shadowing, memory regions/cache (`dcache`, `target-dcache`), tracepoints, solib/objfile handling, CLI command system, observers, and generated delegates from `target-delegates-gen.c`.
- Integration role: this is the glue between high-level GDB commands/state machines and backend target implementations. Backends mostly override `target_ops`; the rest of GDB calls the wrappers here.
- Risks:
  - Heavy reliance on `current_inferior ()` and stack delegation means wrong inferior context can misroute operations.
  - Memory transfer logic is layered and stateful: readonly-section bypass, overlays, dcache, breakpoint shadowing, region permissions, and partial xfers interact in subtle ways.
  - Async/non-stop/commit-resume paths contain invariants enforced by `gdb_assert`; backend bugs likely surface here.
  - File I/O handles survive target closure by being invalidated, not removed; callers must tolerate `EIO` after close.
- Study notes:
  - Read this as the executable counterpart to `gdb/target.h`; the header defines the contract, this file defines default orchestration.
  - The most architecture/backend-sensitive parts are TLS translation, wait/resume, memory xfer, and breakpoint/watchpoint handling.
  - `TARGET_OBJECT_MEMORY` vs `TARGET_OBJECT_RAW_MEMORY` is a key distinction: the former applies GDB policy/caching/breakpoint masking, the latter bypasses most of it.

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

## `sources/binutils-gdb/gdb/target/resume.h`
- Purpose: tiny shared definition for per-thread resume intent.
- Important symbols/configuration:
  - `enum resume_kind { resume_continue, resume_step, resume_stop }`.
- Dependencies: none beyond include guard.
- Integration role: provides a common vocabulary for thread resumption decisions across target/infrun code.
- Risks: minimal, but enum expansion would require auditing switch sites elsewhere.
- Study notes: this file is intentionally narrow; its importance is semantic, not structural.

## `sources/binutils-gdb/gdb/target/target.c`
- Purpose: common target-side helpers that are independent of full `target_ops` stack logic: string reads from target memory and stringification of thread-option bitflags.
- Important symbols/configuration:
  - `partial_memory_read`: tries full read first, then byte-by-byte fallback.
  - `target_read_string` overloads:
    - raw buffer form supports fixed-length or NUL-terminated reads with character width and fetch limit.
    - convenience form returns `unique_xmalloc_ptr<char>`.
  - `to_string (gdb_thread_options)`: maps `GDB_THREAD_OPTION_CLONE` and `GDB_THREAD_OPTION_EXIT`.
- Dependencies: relies on externally provided `target_read_memory` and on `gdb/target/target.h` declarations.
- Integration role: reusable support code for consumers that need robust best-effort string reads from inferior memory without depending on backend specifics.
- Risks:
  - `partial_memory_read` degrades to byte-at-a-time reads on failure, which is correct but potentially expensive.
  - For multibyte character widths, NUL detection is “all bytes zero”; callers must ensure width matches target string encoding assumptions.
  - `fetchlimit` bounds reads but does not guarantee zero-copy or exact read sizing.
- Study notes:
  - This file belongs to the lighter-weight `target/` sub-API, not the heavyweight `gdb/target.c` dispatcher.
  - The two `target_read_string` APIs are worth distinguishing: one returns partial-read metadata, the other is convenience-only.

## `sources/binutils-gdb/gdb/target/target.h`
- Purpose: lighter-weight shared target utility declarations, separate from the main `gdb/target.h` backend interface.
- Important symbols/configuration:
  - `gdb_thread_option` / `gdb_thread_options`.
  - Common memory/process APIs expected from the client layer: `target_read_memory`, `target_write_memory`, `target_wait`, `target_continue`, `target_stop_and_wait`, `target_mourn_inferior`.
  - String-reading helpers: `target_read_string`.
  - Terminal ownership API: `target_terminal` and `target_terminal_state`.
- Dependencies: `target/waitstatus.h`, `target/wait.h`, enum-flags utilities.
- Integration role: exposes portable helper interfaces used by common/nat/target code without pulling in the full `target_ops` definition.
- Risks:
  - This is described as a “stopgap until more code is shared”, so layering may be transitional and somewhat uneven.
  - `target_terminal` is global/static-state driven; misuse across UIs or nested operations can cause subtle terminal state bugs.
- Study notes:
  - Distinguish this header from `gdb/target.h`: this one is about common utilities and process/memory hooks, not backend vtable definition.
  - The `target_terminal::scoped_restore_terminal_state` helper is a useful pattern for temporary terminal transitions.

## `sources/binutils-gdb/gdb/target/wait.h`
- Purpose: defines wait-option flags passed to `target_wait`.
- Important symbols/configuration:
  - `enum target_wait_flag { TARGET_WNOHANG = 1 }`.
  - `DEF_ENUM_FLAGS_TYPE (..., target_wait_flags)`.
- Dependencies: enum-flags utility header.
- Integration role: shared typed bitflag API for blocking vs non-blocking wait behavior.
- Risks: small file, but any new flag requires auditing stringification and logic in higher layers such as `target_options_to_string`.
- Study notes: simple header, but `TARGET_WNOHANG` is used in async/non-stop invariant checks.

## `sources/binutils-gdb/gdb/target/waitstatus.c`
- Purpose: implementation of debug-string formatting for `target_waitstatus`.
- Important symbols/configuration:
  - `target_waitstatus::to_string ()` prints kind-specific payloads.
  - Uses `target_waitkind_str` and `gdb_signal_to_symbol_string`.
  - `DIAGNOSTIC_ERROR_SWITCH` forces exhaustive enum handling at compile time.
- Dependencies: `waitstatus.h`, signal stringification.
- Integration role: diagnostics/logging support for wait-event reporting.
- Risks:
  - New `TARGET_WAITKIND_*` values must be added here or compilation should fail due to the diagnostics pragma.
  - `EXECD` formatting assumes stored pathname lifetime is valid, which depends on correct `target_waitstatus` ownership behavior.
- Study notes: concise but useful for understanding which wait kinds carry payload data.

## `sources/binutils-gdb/gdb/target/waitstatus.h`
- Purpose: defines the target wait-event model, including event kinds, helper predicates/stringifiers, ownership-aware `target_waitstatus`, and extended stop reasons.
- Important symbols/configuration:
  - `enum target_waitkind`: exited/stopped/signalled/load/fork/vfork/exec/syscall/spurious/ignore/history/resume/thread lifecycle events.
  - Helpers: `is_new_child_status`, `target_waitkind_str`.
  - `struct target_waitstatus`:
    - kind-tagged union payload.
    - explicit setters/getters.
    - custom copy/move/destructor logic to manage `execd_pathname`.
    - `to_string ()` declaration.
  - `enum target_stop_reason`: distinguishes SW breakpoint, HW breakpoint, watchpoint, single-step, etc.
- Dependencies: diagnostics support, `gdb/signals.h`, `ptid_t` visibility through included headers.
- Integration role: canonical event container exchanged between target backends and higher-level infrun logic.
- Risks:
  - Manual union + custom lifetime management means `EXECD` is the sensitive case; incorrect setter/copy/reset usage would leak or double-free.
  - Adding new wait kinds requires synchronized updates in `target_waitkind_str`, `to_string`, and likely many switch sites.
- Study notes:
  - This file is central for event semantics during stop/wait handling.
  - The distinction between `THREAD_CLONED`, `THREAD_CREATED`, and process fork/vfork is explicit and matters for when GDB should add objects to its thread/inferior lists.

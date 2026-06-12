# Research: sources/gcc/libbacktrace/backtrace.c

## Purpose
`backtrace.c` implements `backtrace_full`, the main stack-walking entry point that captures a backtrace and resolves each program counter to file, line, and function information when memory is available.

## Important APIs/Data Structures
- Public entry point: `backtrace_full`.
- Internal callback trampoline: static `unwind`.
- Core local state carrier: `struct backtrace_data`, containing:
  - frame skip count
  - `backtrace_state`
  - client callback and error callback
  - opaque client data
  - accumulated return value
  - `can_alloc` flag controlling degraded behavior
- External APIs used:
  - `_Unwind_Backtrace`
  - `_Unwind_GetIP` or `_Unwind_GetIPInfo`
  - `backtrace_alloc`
  - `backtrace_free`
  - `backtrace_pcinfo`

## Control Flow
- `backtrace_full` initializes `backtrace_data` and increments the user-supplied `skip` by one so the `backtrace_full` frame itself is omitted.
- Before unwinding, it probes allocator availability by attempting `backtrace_alloc(state, 4096, NULL, NULL)`.
- If the probe allocation fails, `can_alloc` is set to `0`; the unwinder will still walk frames, but callbacks receive only program counters with no file/line/function data.
- `_Unwind_Backtrace` drives the traversal and invokes `unwind` for each frame.
- `unwind` fetches the instruction pointer, honors the remaining skip count, decrements `pc` when the IP is not “before instruction”, and then either:
  - calls the client callback directly with null metadata when `can_alloc == 0`, or
  - calls `backtrace_pcinfo` to resolve full source metadata.
- Any non-zero callback result is stored in `ret` and stops unwinding with `_URC_END_OF_STACK`.

## Dependencies
- Includes `config.h`, `unwind.h`, `backtrace.h`, and `internal.h`.
- Depends on GCC/libgcc unwinder APIs and on internal allocator and symbol-resolution helpers.
- Relies on platform macro `HAVE_GETIPINFO` to decide whether richer unwinder metadata is available.

## Integration Points
- Implements the public contract documented in `backtrace.h`.
- Uses the allocator abstraction, so behavior changes depending on whether the build selected `alloc.c`, `mmap.c`, or an instrumented test allocator.
- Forms the runtime target of both `btest.c` and `allocfail.c`, which exercise normal resolution and allocation-failure behavior respectively.
- Hands off per-PC source lookup to `backtrace_pcinfo`, separating frame discovery from debug-info decoding.

## Risks
- The degraded no-allocation path is intentionally lossy: callers still get PCs, but no file/line/function metadata.
- Correctness depends on subtle unwinder semantics, especially whether the reported IP points before or after the current instruction.
- The allocation probe is heuristic rather than a reservation; later allocations inside `backtrace_pcinfo` can still fail after `can_alloc` was set to true.
- The file assumes the unwinder will call the callback at least once or terminate cleanly, leaving some behavior platform-dependent.

## Test/Build Signals
- `Makefile.in` groups `backtrace.c` in `BACKTRACE_FILES`, identifying it as one selectable top-level traversal implementation.
- `btest.c` validates `backtrace_full` against both non-inlined and inlined call stacks.
- `allocfail.c` and `allocfail.sh` explicitly test the path where allocator failure flips `backtrace_full` into no-allocation mode.

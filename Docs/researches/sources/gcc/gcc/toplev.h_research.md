# Research: sources/gcc/gcc/toplev.h

## Purpose

`toplev.h` is the public declaration surface for GCC's top-level compilation driver internals. It publishes the `toplev` lifecycle class, selected compiler-global variables, and utility functions that other parts of GCC use during compilation setup, wrapping up declarations, random-seed management, and reporting.

## Important APIs/Data Structures

- Global option storage:
  - `save_decoded_options`
  - `save_decoded_options_count`
  - `save_opt_decoded_options`
- `class toplev`
  - constructor `toplev(timer *external_timer, bool init_signals)`
  - destructor
  - `int main(int argc, char **argv)`
  - `void finalize()`
  - private helpers `start_timevars()` and `run_self_tests()`
  - private flags `m_use_TV_TOTAL` and `m_init_signals`
- Additional exported functions:
  - declaration and type compilation helpers
  - `init_optimization_passes`
  - `enable_rtl_dump_file`
  - `init_eh`
  - `announce_function`
  - wrapup helpers for global declarations
  - `global_decl_processing`
  - `dump_memory_report`
  - `dump_profile_report`
  - `target_reinit`
  - `print_version`
  - `get_src_pwd` / `set_src_pwd`
  - `get_random_seed` / `set_random_seed`
  - `parse_alignment_opts`
  - `initialize_rtl`
- Published globals:
  - `local_tick`
  - `flag_rerun_cse_after_global_opts`
  - identifier hash tables `ident_hash` and `ident_hash_extra`

## Control Flow

This header does not execute logic, but it describes the intended lifecycle. A `toplev` instance is constructed with optional external timer ownership and signal initialization policy, then `main` runs a compilation, and `finalize` optionally cleans up for reuse. The surrounding declarations expose hooks that other compilation stages call during setup, per-function work, and end-of-unit processing.

The presence of `start_timevars` and `run_self_tests` as private helpers also shows that timing and self-test execution are internal policy decisions of the `toplev` object rather than free-standing APIs.

## Dependencies

- Requires types such as `cl_decoded_option`, `vec`, `tree`, `HOST_WIDE_INT`, and `FILE` from GCC core headers included by consumers.
- Forward-declares `timer` so the interface can refer to timing ownership without including `timevar.h`.
- Runtime definitions live in `toplev.cc` and other implementation files such as `except.cc`.

## Integration Points

- Front ends and middle-end code can include this header to access top-level compilation services without depending on `toplev.cc` internals.
- The optional external `timer *` constructor parameter lets embedders or alternate drivers supply their own timing object instead of letting `toplev` own `TV_TOTAL`.
- `initialize_rtl` and `target_reinit` form explicit integration points between high-level orchestration and target/RTL setup.
- Global declaration wrapup helpers expose top-level end-of-unit logic to language-specific or symbol-table code.

## Risks

- The header publishes many globals and cross-cutting functions, which reflects and reinforces GCC's tightly coupled process-global architecture.
- Consumers must bring in the right surrounding GCC headers; this header intentionally does not stand alone for all dependent types.
- The reuse-oriented `toplev::finalize` API can invite assumptions about reentrancy that `toplev.cc` only partially guarantees.

## Test/Build Signals

- Successful compilation of users of this header is the main build signal because it is largely declarative.
- The interface exposes testable runtime hooks indirectly through `toplev::main`, self-test support, version printing, memory/profile reports, and random-seed management implemented in `toplev.cc`.

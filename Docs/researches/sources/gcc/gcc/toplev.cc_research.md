# Research: sources/gcc/gcc/toplev.cc

## Purpose

`toplev.cc` is the top-level orchestration unit for GCC front-end executables such as `cc1` and `cc1plus`. It wires together process initialization, option decoding, diagnostics setup, plugin lifecycle, backend and language initialization, translation-unit compilation, reporting, and compiler teardown. It also owns several process-global compiler variables exposed through `toplev.h`.

## Important APIs/Data Structures

- Global state exported or managed here:
  - `save_decoded_options`, `save_decoded_options_count`
  - `save_opt_decoded_options`
  - `debug_hooks`
  - `current_function_decl`
  - `local_tick`
  - `random_seed`
  - file handles such as `asm_out_file`, `stack_usage_file`, `callgraph_info_file`
- Lifecycle helpers:
  - `general_init`
  - `backend_init`
  - `lang_dependent_init`
  - `initialize_rtl`
  - `target_reinit`
  - `compile_file`
  - file-scope `finalize`
  - `toplev::main`
  - `toplev::finalize`
- Supporting public utilities:
  - `announce_function`
  - `get_src_pwd` / `set_src_pwd`
  - `get_random_seed` / `set_random_seed`
  - `wrapup_global_declaration_1`
  - `wrapup_global_declaration_2`
  - `wrapup_global_declarations`
  - `dump_memory_report`
  - `print_version`

## Control Flow

`toplev::main` is the primary entry point. It raises stack limits, copies and expands `argv`, performs `general_init`, initializes options, decodes command-line arguments, initializes plugins, handles version/help exits, and then enters `do_compile` unless `exit_after_options` short-circuits execution.

`do_compile` owns the main compiler pipeline. It starts `TV_PHASE_SETUP`, configures machine modes and integer type availability, optionally initializes the backend, runs `lang_dependent_init`, initializes symtab/final/debug/statistics state, invokes `PLUGIN_START_UNIT`, stops setup timing, and then calls `compile_file`. After the main compilation work, it times and runs file-scope `finalize`.

`compile_file` begins parsing timers, calls `lang_hooks.parse_file`, performs syntax-only and WPA short-circuit exits, finalizes the compilation unit when appropriate, runs late parser cleanup hooks, finalizes JSON dump context, emits sanitizer and TM/OMP/file-end work, emits debug/symbol output under `TV_SYMOUT`, attaches `.ident` output, ends auto-profile work, and invokes `PLUGIN_FINISH_UNIT`.

`toplev` object lifetime wraps process-wide timing. If it owns the timer, `start_timevars` initializes `g_timer` on demand and starts `TV_TOTAL`; the destructor stops `TV_TOTAL`, prints the report, deletes the timer, and clears `g_timer`.

There are two teardown layers. The file-scope `finalize` closes output files, removes coverage notes on error, stops statistics/debug facilities, finishes optimization passes, optionally dumps memory/profile/dbg counter reports, and runs `lang_hooks.finish`. The public `toplev::finalize` resets enough global compiler state to allow another `toplev::main` call, including cleaning IPA/cgraph subsystems, option storage, GGC common state, and the global `gcc::context`.

## Dependencies

- Broad GCC core headers covering trees, GIMPLE, RTL, passes, IPA, diagnostics, debug emission, profiling, plugins, context management, dump infrastructure, and target hooks.
- `timevar.h` for compiler-wide timing phases such as `TV_PHASE_SETUP`, `TV_PHASE_PARSING`, `TV_PHASE_OPT_GEN`, `TV_PHASE_LATE_ASM`, `TV_PHASE_FINALIZE`, `TV_SYMOUT`, and `TV_TOTAL`.
- `lang_hooks`, `targetm`, `host_hooks`, and `debug_hooks` for extensible front-end and target behavior.
- System facilities such as signals, `/dev/urandom`, file I/O, and time-of-day functions.

## Integration Points

- Front ends plug in through `lang_hooks` for options, parsing, initialization, post-compilation cleanup, and finalization.
- The backend integrates through target hooks, RTL initialization, register setup, and asm output hooks.
- Plugins integrate at startup, `PLUGIN_START_UNIT`, `PLUGIN_FINISH_UNIT`, and `PLUGIN_FINISH`.
- Diagnostics, SARIF sinks, dump writers, debug emitters, and optimization-record output all hang off top-level lifecycle decisions here.
- Timing integration is explicit: this file is the main owner of phase timing and total compiler timing.
- Optional auxiliary outputs such as stack-usage and callgraph-info files are opened and closed here.

## Risks

- The file coordinates extensive mutable global state. Ordering errors can easily produce latent initialization or teardown bugs.
- Many code paths are gated by flags such as `flag_wpa`, `flag_syntax_only`, `flag_generate_lto`, `flag_compare_debug`, and sanitizer options; unusual flag combinations are a likely source of regressions.
- `toplev::main` is documented as unsafe to call more than once, while `toplev::finalize` only aims to clean up "enough" state for reuse. That wording suggests reentrancy support is partial and fragile.
- Signal-to-ICE conversion in `crash_signal` improves UX but depends on process-global signal handler changes.
- File emission errors are often detected only at close time in `finalize`, so failures can surface late in the pipeline.

## Test/Build Signals

- `run_self_tests` provides a direct build/runtime signal when GCC is built with `CHECKING_P`; otherwise it emits an informational diagnostic that self-tests are not enabled.
- Timer output, memory reports, profile reports, debug-counter dumps, stack-usage files, and callgraph-info files are all observable outputs controlled from this file.
- The abundance of `timevar_*` calls, plugin callbacks, and finalize hooks means successful end-to-end compiler execution is the main practical validation path.
- Several internal correctness checks rely on assertions or fatal diagnostics rather than recoverable errors.
